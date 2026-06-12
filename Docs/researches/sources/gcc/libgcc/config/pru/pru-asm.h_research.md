# Research: sources/gcc/libgcc/config/pru/pru-asm.h

## Purpose
This header provides lightweight assembler macros for PRU libgcc assembly sources, mainly symbol decoration and function-size annotation.

## Important APIs/Data Structures
- Token concatenation helpers `CONCAT1`, `CONCAT2`.
- `SYM(x)`: prefixes labels with `__USER_LABEL_PREFIX__`.
- `FUNC(X)`, `HIDDEN_FUNC(X)`: emit `.type` and optional `.hidden`.
- `ENDFUNC0(X)`, `ENDFUNC(X)`: emit end labels and `.size`.

## Control Flow
- No runtime control flow; this is pure assembler macro infrastructure.

## Dependencies
- Relies on assembler support for `.type`, `.size`, and `__USER_LABEL_PREFIX__`.

## Integration Points
- Included by PRU assembly files such as `mpyll.S` to keep symbol emission consistent.

## Risks
- A malformed macro here would affect every PRU assembly helper that includes it.

## Test/Build Signals
- Build success and correct symbol tables are the relevant signals.
