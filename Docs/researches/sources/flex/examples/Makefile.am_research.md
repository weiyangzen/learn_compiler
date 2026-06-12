# Research: sources/flex/examples/Makefile.am

## Purpose
This Automake fragment defines how example assets are distributed and which example subdirectories are built for flex. It keeps the example suite attached to the main build without making the top-level manifest carry the details.

## Important APIs/data structures
- `EXTRA_DIST` includes `testxxLexer.l`, `debflex.awk`, and `README`.
- `SUBDIRS` descends into `manual` and `fastwc`.

## Control flow
- During distribution, listed files are packaged even if not built directly.
- During normal recursive builds, Automake enters the `manual` and `fastwc` example directories.

## Dependencies
- Depends on Automake recursion and the subordinate example directories.

## Integration points
- Connects standalone example sources to the main repository build and release process.
- Pairs with `examples/fastwc/Makefile.am` for the more detailed fastwc bundle.

## Risks
- Minimal technical risk; stale distribution lists are the main maintenance concern.
- Example directories not listed here would silently drop out of recursive builds.

## Test/build signals
- Keeping examples in `SUBDIRS` indicates they are treated as maintained artifacts, not archival samples only.
- Shipping `testxxLexer.l` and `debflex.awk` via `EXTRA_DIST` suggests they are reference materials even when not compiled.
