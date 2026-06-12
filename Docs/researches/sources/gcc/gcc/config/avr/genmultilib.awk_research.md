# Research: sources/gcc/gcc/config/avr/genmultilib.awk

## Purpose
`genmultilib.awk` is an AWK-based generator that converts AVR MCU/core metadata into GCC multilib makefile variables. It emits a makefile fragment defining which AVR multilib variants exist, which are required, and when one variant can be reused for another.

## Important APIs/Data Structures
- Output accumulators: `m_options`, `m_dirnames`, `m_required`, and `m_reuse`, corresponding to GCC multilib make variables.
- Feature option mappings:
  - `msp8` / `tiny-stack`
  - `mshort-calls` / `short-calls`
  - optional `mdouble=` and `mlong-double=` multilib axes
- Input parsing logic keyed on `AVR_MCU(...)` lines from AVR MCU definitions.
- State maps like `option[]`, `multilibs[]`, and `have[]` to deduplicate generated combinations.

## Control Flow
- `BEGIN` initializes option names, feature detection from configure-time variables, and optional filtering by `with_multilib_list`.
- Comment lines are copied into the output header until the first blank line, preserving licensing/context comments.
- For each `AVR_MCU` line, the script normalizes fields and distinguishes architecture rows (`col[5] == "NULL"`) from concrete device rows.
- Architecture rows populate core-level `MULTILIB_OPTIONS` and directory names.
- Device rows inspect `dev_attribute` bits to decide whether extra `msp8` or `mshort-calls` variants are required and then append double/long-double variants and reuse rules.
- `END` emits the final makefile variables with the enabled option axes.

## Dependencies
- Consumes AVR MCU definitions from `avr-mcus.def`, inferred from comments and parsing shape.
- Depends on configure-time shell substitutions such as `HAVE_DOUBLE32`, `HAVE_LONG_DOUBLE64`, `with_double`, and `with_multilib_list`.
- Must stay aligned with driver normalization logic in [`driver-avr.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/avr/driver-avr.cc) for double/long-double option semantics.

## Integration Points
- Produces `t-multilib-avr`-style makefile data consumed by GCC's build system.
- Mirrors option concepts that also appear in [`avr.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/avr/avr.h), especially `msp8` and `mshort-calls`.
- The generated reuse rules reduce redundant library builds when double/long-double combinations collapse to the same ABI result.

## Risks
- The script relies on a fixed column count and specific `AVR_MCU` textual shape; upstream metadata formatting changes can break generation.
- Multilib combinatorics are subtle. The reuse logic for double/long-double depends on assumptions that also appear in the driver.
- AWK string handling and makefile escaping are brittle compared with compiled generators; regressions may only appear during full toolchain builds.

## Test/Build Signals
- Build signal: filter-style generator from stdin to stdout.
- Strong validation includes golden tests for emitted `MULTILIB_*` variables and consistency checks against the configured floating-type defaults.
- Full multilib toolchain builds are the real integration test because output correctness affects library directory layout and selection.
