# Research: sources/gcc/gcc/config/c6x/c6x-isas.def

## Purpose
This definition file enumerates the supported TI C6x ISA names, enum tags, and feature-flag combinations for `-march`. It is shared input used by both option handling and generated option tables.

## Important APIs/Data Structures
- Repeated `C6X_ISA(NAME, ENUM_VALUE, FLAGS)` invocations define:
  - user-visible `-march` strings such as `"c62x"` and `"c674x"`
  - corresponding `c6x_cpu_t` enum values
  - cumulative instruction-feature flags like `C6X_INSNS_C62X | C6X_INSNS_C64X`

## Control Flow
- This file is included with different `C6X_ISA` macro definitions depending on the consumer.
- In `c6x-opts.h`, inclusion expands into enum members.
- Other consumers, including generated option tables, can reinterpret the same list as string-to-feature mappings.

## Dependencies
- Depends on the includer defining `C6X_ISA`.
- Assumes feature-bit macros such as `C6X_INSNS_C64XP` exist in surrounding C6x backend code.

## Integration Points
- Serves as a single source of truth for C6x ISA naming and feature coverage.
- Links user-facing option parsing to backend instruction-availability modeling.

## Risks
- Because it is a macro-driven include file, mistakes can affect multiple generated artifacts at once.
- Feature-flag combinations are cumulative and easy to get subtly wrong for plus-variants.

## Test/Build Signals
- Option-table generation and `-march` parsing tests should confirm every ISA name maps to the expected backend feature mask.
- Backend instruction-availability tests should verify each listed CPU exposes the intended instruction subsets.
