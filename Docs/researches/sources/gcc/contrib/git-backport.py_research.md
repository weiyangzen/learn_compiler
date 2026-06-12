# Research: sources/gcc/contrib/git-backport.py

## Purpose
`git-backport.py` is a thin automation wrapper for backporting a single git revision and then fixing any ChangeLog filename drift introduced by the cherry-pick.

## Important APIs/data structures
It computes `script_folder` and `fixup_script` so it can invoke the sibling `git-fix-changelog.py`. The only CLI datum is the positional `revision`.

## Control flow
Under `__main__`, the script parses one revision argument, runs `git cherry-pick -x <revision>` using `subprocess.run(..., shell=True)`, and then runs the changelog-fixup script unconditionally. There is no return-code inspection between steps.

## Dependencies
Depends on `git`, Python 3 stdlib, and `contrib/git-fix-changelog.py`. The repository must be in a state where `git cherry-pick` is meaningful.

## Integration points
It is exposed via the `gcc-backport` alias installed by `gcc-git-customization.sh` and chains directly into GCC’s changelog verification/fix-up path.

## Risks
Because it ignores the cherry-pick exit status, it will still attempt changelog repair after conflicts or a failed cherry-pick. Using `shell=True` with an interpolated revision is also a quoting risk if inputs are untrusted, though the expected caller is a developer in a local repo.

## Test/build signals
No dedicated tests. Operational success requires a clean cherry-pick with `-x` and a subsequent successful run of `git-fix-changelog.py`.
