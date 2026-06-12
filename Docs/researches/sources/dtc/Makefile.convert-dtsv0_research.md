# Research: sources/dtc/Makefile.convert-dtsv0

## Purpose
Declares the source and generated-object inventory for the `convert-dtsv0` utility so the top-level makefile can embed it cleanly.

## Important APIs/Data Structures
- `CONVERT_SRCS` lists handwritten sources: `srcpos.c` and `util.c`.
- `CONVERT_GEN_SRCS` lists generated lexer output: `convert-dtsv0-lexer.lex.c`.
- `CONVERT_OBJS` derives the final object list from both sets.

## Control Flow
- No executable logic beyond variable expansion; it is included by the top-level `Makefile`.
- The parent makefile uses these variables to build the `convert-dtsv0` binary and to include dependency files.

## Dependencies
- Assumes flex-generated `convert-dtsv0-lexer.lex.c`.
- Depends on shared utility modules `srcpos.c` and `util.c`.

## Integration Points
- Included from `sources/dtc/Makefile`.
- Its variables are consumed by the `convert-dtsv0` target and by `.SECONDARY` dependency handling there.

## Risks
- Minimal fragment means correctness depends entirely on the parent makefile wiring.
- Any added converter source file must be listed here or the legacy make build will silently omit it.

## Test/Build Signals
- Build participation is indirect through the top-level make and CI jobs that still exercise the make path.
