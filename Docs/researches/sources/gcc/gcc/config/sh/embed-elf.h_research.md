# Research: sources/gcc/gcc/config/sh/embed-elf.h

## Purpose
This header customizes ELF-based SH embedded targets, mainly around symbol naming and libgcc selection. It ensures embedded multilib variants link the right support libraries for division and cache-maintenance helpers.

## Important APIs/Data Structures
- `USER_LABEL_PREFIX "_"` changes user-visible symbol naming to the embedded-target convention.
- `LIBGCC_SPEC` is the substantive payload: it selects cache-invalidate helper libraries and extra libgcc variants based on SH4 generation and `-Os`.

## Control Flow
- The file is purely spec-driven.
- `LIBGCC_SPEC` checks `m4-100*`, `m4-200*`, `m4-300*`, `m4-340`, `m4a*`, and `Os` options to order libgcc and `ic_invalidate_array_*` libraries appropriately.
- The comments explain a specific control-flow intent: for SH2 with `-mdiv=call-table`, the non-size-optimized link path still appends `-lgcc-Os-4-200` so the needed helper remains available.

## Dependencies
- Depends on the GCC driver spec language and the SH multilib option names.
- Assumes the named libraries are produced by the surrounding GCC/libgcc build.
- Typically layers on top of the generic SH ELF configuration.

## Integration Points
- Affects final link lines for embedded ELF SH targets, especially division-support and cache-maintenance helper resolution.
- Bridges gaps between space-optimized and speed-optimized libgcc helper availability across SH sub-architectures.

## Risks
- The spec is tightly coupled to multilib naming conventions; renaming or removing a library variant breaks links immediately.
- Ordering matters: this header relies on later libraries overriding earlier ones for selected helpers.
- The behavior is non-obvious from the command line, which makes link regressions harder to diagnose.

## Test/Build Signals
- Multilib link tests should cover `-Os` and non-`-Os` builds across the listed SH4 variants.
- A focused regression test is to link code using `-mdiv=call-table` on SH2 and ensure the expected helper resolves.
