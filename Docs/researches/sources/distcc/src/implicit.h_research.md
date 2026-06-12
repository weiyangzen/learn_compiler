# Research: sources/distcc/src/implicit.h

## Purpose
- Declares the helper that canonicalizes implicit-compiler command lines.

## Important APIs/Data Structures
- Exports `dcc_find_compiler(char **argv, char ***);`.
- No structs or enums are defined here.

## Control Flow
- Declarative only. The implementation in `implicit.c` inspects argv content and may construct a rewritten vector.

## Dependencies
- Self-contained header with one prototype.
- Real behavior depends on filename classification and argv utility helpers in the implementation.

## Integration Points
- Consumed by argument-scanning code and developer harnesses such as `h_scanargs.c`.

## Risks
- The unnamed third parameter in the prototype keeps the contract terse but less self-documenting.
- Callers must already understand ownership expectations for the returned argv array.

## Test/Build Signals
- Very small public surface.
- Link-time checks through `h_scanargs.c` and parser code are the practical validation path.
