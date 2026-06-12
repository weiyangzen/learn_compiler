# Research: sources/gcc/gcc/m2/gm2-gcc/m2langdump.h

## Purpose
`m2langdump.h` is a minimal declaration header for language-dump filtering logic. Within the allowed file set it only exposes one predicate used to decide whether tree dumping is required for a function declaration.

## Important APIs/data structures
- Sole exported API: `M2LangDump_IsDumpRequiredTree(tree fndecl, bool defaultvalue)`.
- Uses the standard gm2 `EXTERN` linkage macro pattern and GCC `tree` values.

## Control flow
- No executable logic is present here.
- The interface implies a simple decision function that takes a function declaration and a fallback default.

## Dependencies
- Depends on prior inclusion of GCC `tree`.
- Follows the same header pattern as the rest of `gm2-gcc`.

## Integration points
- Likely included by dump-generation or diagnostics code that wants language-specific control over whether a function should be dumped.
- The header comment references `m2langdump.cc`, but that implementation file is outside the allowed source list.

## Risks
- With only a declaration visible here, semantic expectations are opaque; callers must infer behavior from the name alone.
- Because the implementation is not in the provided set, interface drift cannot be checked from these files.

## Test/build signals
- No tests or implementation in this file.
- Build signal is simply that consumers can link against the implementation unit that defines `M2LangDump_IsDumpRequiredTree`.
