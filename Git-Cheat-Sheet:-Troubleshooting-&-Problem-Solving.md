# Git Cheat Sheet: Troubleshooting & Problem Solving

## Undoing Changes

- **Undo last commit (move to the state before the last commit)**:
  ```bash
  git reset --soft HEAD~1
  ```

- **Hard reset to a specific commit (WARNING: removes all changes after the specified commit)**:
  ```bash
  git reset --hard [commit-SHA]
  ```

- **Discard changes in working directory**:
  ```bash
  git checkout -- [file-name]
  ```

- **Remove file from staging area**:
  ```bash
  git reset HEAD [file-name]
  ```

## Reflog: A Lifesaver

- **Display all actions in the repo (great for finding lost commits)**:
  ```bash
  git reflog
  ```

- **Recover a lost commit**:
  ```bash
  git checkout [commit-SHA-from-reflog]
  ```

## Handling Merge Conflicts

- **Display merge conflicts**:
  ```bash
  git status
  ```

- **Abort a merge**:
  ```bash
  git merge --abort
  ```

## Stashing Changes

- **Stash current changes (temporarily saves changes without committing)**:
  ```bash
  git stash
  ```

- **Apply stashed changes**:
  ```bash
  git stash apply
  ```

- **List all stashed changes**:
  ```bash
  git stash list
  ```

- **Drop the latest stash**:
  ```bash
  git stash drop
  ```

## Reverting Changes

- **Revert a commit (creates a new commit that undoes changes)**:
  ```bash
  git revert [commit-SHA]
  ```

## Searching

- **Search for a keyword in commit messages**:
  ```bash
  git log --grep=[keyword]
  ```

- **Search for changes in the code history**:
  ```bash
  git log -S"[code or text fragment]"
  ```

## Miscellaneous

- **Change the last commit message**:
  ```bash
  git commit --amend
  ```

- **Add changes to the last commit**:
  ```bash
  git add [file-name]
  git commit --amend --no-edit
  ```

- **Checkout a previous state of a file**:
  ```bash
  git checkout [commit-SHA] -- [file-name]
  ```

- **Clone a specific branch**:
  ```bash
  git clone [URL] -b [branch-name]
  ```

## Renaming Branches

- **Rename a local branch (when you are on the branch)**:
  ```bash
  git branch -m [new-branch-name]
  ```

- **Rename a local branch (when you are not on the branch)**:
  ```bash
  git branch -m [old-branch-name] [new-branch-name]
  ```

- **Rename a remote branch**:
  ```bash
  git branch -m [old-branch-name] [new-branch-name]     # Rename local branch
  git push [remote-name] --delete [old-branch-name]     # Delete old remote branch
  git push [remote-name] [new-branch-name]              # Push new local branch
  git push [remote-name] -u [new-branch-name]           # Reset the upstream branch
  ```

## Deleting Branches

- **Delete a local branch**:
  ```bash
  git branch -d [branch-name]  # Safe delete (only if branch is merged)
  git branch -D [branch-name]  # Force delete (be careful)
  ```

## Diffs

- **Show differences between working directory and last commit**:
  ```bash
  git diff
  ```

- **Show differences between staged changes and last commit**:
  ```bash
  git diff --cached
  ```

- **Show differences between two branches**:
  ```bash
  git diff [branch1]..[branch2]
  ```

## Bisecting

- **Use binary search to find a commit that introduced a bug**:
  ```bash
  git bisect start
  git bisect bad                # Mark current version as bad
  git bisect good [commit-SHA]  # Mark last known good version
  ```

  Git will then checkout a commit halfway between the known good and bad commits. You test the project. If it's good, type `git bisect good`, or if it's bad, type `git bisect bad`. Git will keep narrowing it down until it pinpoints the exact commit that introduced the issue.

- **End bisect session**:
  ```bash
  git bisect reset
  ```

## Pretty Logs

- **Show log in a pretty format**:
  ```bash
  git log --oneline
  ```

- **Show log as a graph**:
  ```bash
  git log --oneline --graph --all --decorate
  ```

## Rebasing

- **Rebase the current branch onto another branch**:
  `git rebase [base-branch]`

- **Rebase interactively** (lets you edit, squash, reorder, drop commits):
  `git rebase -i [base-branch OR commit-SHA]`

- **Continue rebase after resolving conflicts**:
  `git rebase --continue`

- **Abort the rebase operation**:
  `git rebase --abort`

- **Skip a commit during interactive rebase**:
  `git rebase --skip`

- **Squashing Commits using interactive rebase**: 
  During an interactive rebase (`git rebase -i [base-branch]`), replace `pick` with `squash` or `s` next to the commit messages you want to squash into the previous commit.

- **Editing a commit during interactive rebase**: 
  Replace `pick` with `edit` or `e` next to the commit message you want to amend. After making changes, continue the rebase using `git rebase --continue`.

- **Dropping a commit during interactive rebase**: 
  Simply delete the line of the commit you want to drop.

Note: Be careful when using rebasing, as it modifies the commit history. Always communicate with your team before performing any rebasing on shared branches.

## Git Shortcuts

For a smoother experience with Git, you can set up aliases for frequently used commands:

- **Set a Git alias**:
  ```bash
  git config --global alias.[shortcut-name] '[original-command]'
  ```

  For instance, if you often use `git log --oneline`, you could set up a shortcut like this:
  ```bash
  git config --global alias.lol 'log --oneline'
  ```

  Afterwards, you can simply type `git lol` to execute `git log --oneline`.
Alright! Here's a plain text format for rebasing commands:

## Conclusion

Remember, Git is a powerful tool, and with great power comes the potential for great mishaps. Always make sure you understand what a command does, especially when dealing with resets, rebases, or other operations that modify commit history. Backup important data when necessary, and collaborate responsibly with your team.