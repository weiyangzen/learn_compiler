# Research: sources/gcc/libgcc/config/pru/lib2bitcountHI.c

## Purpose
This file instantiates libgcc bit-counting helpers for PRU by configuring `libgcc2.c` for the target’s word and mode types.

## Important APIs/Data Structures
- Typedefs for PRU-sized integer modes: `sint32_type`, `uint32_type`, `sint16_type`, `uint16_type`, `sint08_type`, `uint08_type`, `word_type`.
- Token-pasting macros `C3B`/`C3`.
- Feature-selection macros: `L_clzsi2`, `L_ctzsi2`, `L_ffssi2`, `L_paritysi2`, `L_popcountsi2`.

## Control Flow
- No local runtime logic; the file sets macros and includes `libgcc2.c`, which then emits only the requested bit-manipulation helpers.

## Dependencies
- Depends directly on `libgcc2.c` honoring the `L_*` and type macros.

## Integration Points
- Part of PRU libgcc build plumbing for bit-count, parity, and first-set-bit helpers.

## Risks
- Type-mode mismatch would generate incorrectly sized helpers.
- Because logic is inherited from `libgcc2.c`, subtle behavior changes can arrive from upstream there rather than this wrapper.

## Test/Build Signals
- Build signal is successful instantiation of the expected helper set.
- Runtime validation should cover 32-bit CLZ/CTZ/FFS/parity/popcount semantics.
