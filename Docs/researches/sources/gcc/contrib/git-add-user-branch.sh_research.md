# Research: sources/gcc/contrib/git-add-user-branch.sh

## Purpose
This helper creates a new personal upstream branch in GCC’s per-user refs namespace and then creates a matching local branch tracking that remote ref.

## Important APIs/data structures
It reads git config keys `gcc-config.userpfx` and `gcc-config.user`, strips an optional `<prefix>/` from the requested branch name with `sed`, and pushes to `refs/users/<user>/heads/<branch>`. The script treats the two positional arguments as `<branch-name>` and `<start-point>`.

## Control flow
The script checks that exactly two arguments were provided, loads the personal-prefix and username configuration created by `gcc-git-customization.sh`, normalizes the branch name, validates that the result is nonempty, pushes `<start-point>` into the user namespace on `users/<prefix>`, fetches that remote, then creates a local branch `<prefix>/<branch>` from `remotes/users/<prefix>/<branch>`. It ends by printing the push command to reuse later.

## Dependencies
Depends on a git repository already configured with the `users/<prefix>` remote and the `gcc-config.*` keys. Requires `git` and `sed`.

## Integration points
This is downstream of `gcc-git-customization.sh` and upstream of normal branch-sharing workflows on gcc.gnu.org personal refs.

## Risks
It assumes remote permissions and namespace layout are correct. There is minimal validation on branch names beyond emptiness. A failed push or fetch aborts the script because of `set -e` in the shebang.

## Test/build signals
Success means the remote push, fetch, and local branch creation all complete and the script prints the follow-up `git push users/<prefix> <prefix>/<branch>` command.
