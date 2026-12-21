# CommitCraft

Validate Conventional Commit messages and generate a simple changelog from a text file containing one commit subject per line.

## Build
```sh
cargo build --release
```

## Commands
```sh
commitcraft check "feat(api): add pagination"
commitcraft changelog commits.txt
```
Accepted types: feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert. Blank lines and lines beginning with # are ignored in changelog input.
