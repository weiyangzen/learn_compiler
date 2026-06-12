# Research: sources/gcc/libgcc/mkheader.sh

## Purpose
Generates `libgcc_tm.h` from environment-provided defines and header lists. It is a small build-time code generator that normalizes target-specific preprocessor configuration into a single includable header.

## Important APIs/data structures
- Environment inputs: `DEFINES` and `HEADERS`.
- Emits include guards `LIBGCC_TM_H`, a generated-file comment, `#define` blocks, and `#include` lines.

## Control flow
The script prints the header guard prologue, iterates over each token in `DEFINES` to emit an `#ifndef`/`# define`/`#endif` stanza, then iterates over `HEADERS` to emit quoted includes. It closes with the include guard epilogue.

## Dependencies
- POSIX shell.
- `sed` is used to split `NAME=value` forms into macro names and definitions.

## Integration points
- Feeds build rules that need a generated `libgcc_tm.h`.
- The generated header is included by core runtime sources like `libgcc2.c` and `offloadstuff.c`.

## Risks
- Depends on whitespace-tokenized environment variables; unusual filenames or macro values containing spaces would be problematic.
- No validation of duplicate or malformed defines.

## Test/build signals
- Build signal is that generated `libgcc_tm.h` compiles when included by `libgcc` sources.
- Practical validation comes from the downstream `libgcc` build using the produced header without missing target macros.
