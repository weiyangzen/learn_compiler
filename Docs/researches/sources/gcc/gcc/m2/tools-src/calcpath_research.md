# Research: sources/gcc/gcc/m2/tools-src/calcpath

## Purpose
Computes a derived path used by build scripts: if the second component is relative, it returns `$1/$2/$3`; if absolute, it returns `$2/$3`. It also validates the resulting path relative to the given subdirectory.

## Important APIs/data structures
- Shell functions `Usage` and `die`.
- Main positional-argument logic using `$1`, `$2`, and `$3`.

## Control flow
- Expects exactly three arguments.
- Chooses the output path by checking whether `$2` begins with `/`.
- Changes directory to `$3` first as a legality check, then tries `cd "$the_path"` in a subshell.
- Prints the resolved path on success or emits an error and exits nonzero on failure.

## Dependencies
- Standard POSIX shell environment with `cd`, `printf`, and `case`.
- Relies on the current filesystem layout rather than performing string-only normalization.

## Integration points
- Intended for build or configure scripts that need a validated derived path, not just concatenation.

## Risks
- The validation step first runs `cd "$3"`, so correctness depends on the current working directory and relative-path semantics.
- The usage text contains a typo (`pathcompinent2`), which is harmless but signals limited polish.
- The script does not canonicalize symlinks or `..` segments.

## Test/build signals
- Good test signal is exercising relative and absolute `$2` cases plus an invalid path case.
- Build integration is lightweight; failure mode is a nonzero exit and a clear error message on stderr.
