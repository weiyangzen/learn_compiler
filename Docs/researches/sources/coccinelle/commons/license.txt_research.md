# Research: sources/coccinelle/commons/license.txt

## Purpose
`license.txt` contains the full licensing terms for the `commons` library: LGPL 2.1 plus a special linking exception that permits static or dynamic linking into executables under terms chosen by the distributor, subject to the stated conditions.

## Important APIs/data structures
- No executable APIs or code structures.
- The key legal structures are:
  - the special exception for linking with a publicly distributed version of the library;
  - the embedded full GNU Lesser General Public License v2.1 text;
  - the standard warranty disclaimer and source-distribution obligations.

## Control flow
- The top of the file establishes the project-specific exception first.
- The remainder follows the LGPL’s standard legal progression: preamble, definitions, copying/distribution/modification conditions, and warranty limitations.

## Dependencies
- Referenced by source-file headers and by `copyright.txt`.
- Governs redistribution of the OCaml sources and any derived library artifacts such as `common.cma`.

## Integration points
- Packagers and downstream projects must consult this file when bundling or linking the library.
- The special exception materially affects integration with non-LGPL executables, making this file part of the library’s integration contract even though it is non-code.

## Risks
- If downstream users miss the project-specific exception or separate it from the LGPL text, they may over-restrict or mis-handle redistribution.
- The file is long and static; maintainers must ensure source headers and packaging metadata continue to reference the correct version and exception.

## Test/build signals
- No runtime tests or build procedures.
- Strong build/distribution signal: the library is intended to be linked broadly, and the exception is there to reduce adoption friction.
