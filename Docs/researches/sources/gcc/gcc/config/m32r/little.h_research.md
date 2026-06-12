# Research: sources/gcc/gcc/config/m32r/little.h

## Purpose
Selects little-endian configuration for the M32R target by setting one target macro.

## Important APIs/Data Structures
- `TARGET_LITTLE_ENDIAN 1`: compile-time switch consumed by `m32r.h` and `m32r.cc`.

## Control Flow
No runtime logic. Inclusion of this header changes later macro expansion so byte/word endianness macros and trampoline encodings resolve to little-endian behavior.

## Dependencies
- Depends on `m32r.h` honoring `TARGET_LITTLE_ENDIAN` when defining `TARGET_BIG_ENDIAN`, `BYTES_BIG_ENDIAN`, `WORDS_BIG_ENDIAN`, and endian-sensitive code generation details.

## Integration Points
- Included by little-endian M32R multilib or subtarget configuration.
- Influences assembly file start (`.little`), predefined endianness builtins, and trampoline word constants in `m32r.cc`.

## Risks
- This header only flips one macro, so inclusion order matters. If another header sets conflicting endianness state, the target can become inconsistent.

## Test/Build Signals
- Expected signals are assembly output containing `.little`, correct predefined endian macros, and endian-correct trampoline constants or data layout in generated code.
