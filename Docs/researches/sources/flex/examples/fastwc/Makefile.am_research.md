# Research: sources/flex/examples/fastwc/Makefile.am

## Purpose
This file declares the fastwc example bundle for distribution. It packages multiple flex-based `wc` variants plus a plain C baseline used to compare performance and rule-structure tradeoffs.

## Important APIs/data structures
- `EXTRA_DIST` lists `wc1.l` through `wc5.l`, `mywc.c`, and `README`.

## Control flow
- No build targets are defined here; the file mainly controls what enters release tarballs and example documentation bundles.
- Recursive entry is handled by the parent examples Makefile.

## Dependencies
- Depends on Automake distribution handling.

## Integration points
- Groups the fastwc progression examples into one distributable teaching package.
- Supports readers comparing scanner-optimization patterns across the five lexer specs and the C baseline.

## Risks
- Since these are example-only artifacts, the main risk is drift between README explanations and shipped files.

## Test/build signals
- Multiple near-duplicate lexer files imply this directory is pedagogical, showing incremental optimization effects rather than delivering one canonical tool.
