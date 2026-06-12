# Research: sources/gcc/contrib/gcc-git-customization.sh

## Purpose
This interactive shell script bootstraps local git configuration for GCC development. It installs aliases, user identity, upstream naming, personal namespace tracking, and an optional commit hook so a repository clone behaves like a GCC contributor workspace.

## Important APIs/data structures
The only defined function is `ask(question, default, var)`, which prompts and writes the selected value into a named shell variable via `eval`. The script programs git config keys such as `gcc-config.upstream`, `gcc-config.user`, `gcc-config.userpfx`, `remote.users/<prefix>.*`, and aliases including `gcc-descr`, `gcc-undescr`, `gcc-backport`, `gcc-fix-changelog`, and `gcc-commit-mklog`.

## Control flow
The script first installs noninteractive aliases and diff/send-email defaults. It then discovers or prompts for `user.name`, `user.email`, the upstream remote, the gcc.gnu.org account name, and the local prefix used for shareable branches. If requested, it installs `contrib/prepare-commit-msg` into the git hooks directory. Finally it creates a `users/<prefix>` remote mapping GCC personal refs into local tracking and fetches it.

## Dependencies
Depends on `git`, `sed`, `awk`, `whoami`, optional `getent` or `id -F`, and companion scripts in `contrib/`.

## Integration points
It is the configuration producer for `git-add-user-branch.sh`, `git-fetch-vendor.sh`, `git-descr.sh`, `git-undescr.sh`, and commit-message tooling driven through aliases.

## Risks
It mutates repository-local git config and may overwrite an existing `prepare-commit-msg` hook by moving it aside. `pushurl` is read only implicitly; if unset, personal remote push behavior relies on the inherited URL. The use of `eval` in `ask` assumes trusted prompt inputs.

## Test/build signals
No explicit tests. The success signal is a populated git config plus a successful `git fetch users/<prefix>` at the end.
