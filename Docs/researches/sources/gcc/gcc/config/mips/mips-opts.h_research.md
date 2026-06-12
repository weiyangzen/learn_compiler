# Research: sources/gcc/gcc/config/mips/mips-opts.h

## Purpose
This header centralizes MIPS option-enumeration types and sentinel values used by target option handling.

## Important APIs/Data Structures
- `enum mips_code_readable_setting` for `-mcode-readable`.
- `enum mips_ieee_754_setting` for `-mabs` and `-mnan`.
- `enum mips_r10k_cache_barrier_setting` for `-mr10k-cache-barrier`.
- Sentinel constants `MIPS_ARCH_OPTION_FROM_ABI` and `MIPS_ARCH_OPTION_NATIVE`.
- `enum mips_cb_setting` for `-mcompact-branches=`.
- `enum mips_explicit_relocs` for `-mexplicit-relocs=`.

## Control Flow
This header is declarative. Option parsing and later target decision code use the enums and sentinel constants to represent normalized option states.

## Dependencies
- Consumed by MIPS target option code and possibly generated option-table logic.

## Integration Points
- Serves as shared vocabulary between option parsing, driver logic, and backend decision code.

## Risks
- These enums are part of the internal option ABI. Reordering or changing semantics can silently break assumptions in switch statements and tables elsewhere.

## Test/Build Signals
Signals are successful target compilation and option-handling tests that cover the represented setting spaces.
