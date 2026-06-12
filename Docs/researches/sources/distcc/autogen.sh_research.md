# Research: sources/distcc/autogen.sh

## Purpose
`autogen.sh` regenerates the Autoconf-derived build machinery needed before running `configure` in a source checkout.

## Important APIs/Data Structures
- Tool variables: `ACLOCAL`, `AUTOHEADER`, `AUTOCONF`.
- Derived paths: `srcdir` from `dirname "$0"` and `builddir` from `pwd`.
- Calls `aclocal -I m4`, `autoheader`, and `autoconf` in sequence.

## Control Flow
The script exits on error via `-e`. It first verifies `autoconf` exists, then runs `aclocal` in the source tree while writing `aclocal.m4` into the build directory, ensures `src/` exists so `autoheader` can emit `src/config.h.in`, runs `autoconf` to write `configure`, marks that script executable, and prints the next `./configure` command depending on whether the build is in-tree or out-of-tree.

## Dependencies
- POSIX shell.
- `aclocal`, `autoheader`, `autoconf`.
- The `m4/` macro directory and `configure.ac`.

## Integration Points
- First step in CI and contributor bootstrap flows before `./configure`.
- Produces artifacts consumed by `Makefile.in` and the rest of the build.

## Risks
- Uses `which` for tool discovery and assumes compatible tool versions.
- Relative directory assumptions can break if invoked from an unusual location.

## Test/Build Signals
The success signal is generation of `aclocal.m4`, `src/config.h.in`, and executable `configure` with no shell error. CI workflows explicitly use this script before configuration.
