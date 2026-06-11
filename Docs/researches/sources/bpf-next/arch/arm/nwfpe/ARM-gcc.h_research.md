# Research: sources/bpf-next/arch/arm/nwfpe/ARM-gcc.h

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/nwfpe/ARM-gcc.h`
Purpose: compiler/typedef adaptation layer for the old SoftFloat/NWFPE codebase under GCC-style compilers. Important symbols: integer typedefs (`bits32`, `float64` support types), `BITS64`, `LIT64`, `INLINE`, and extensive `__LIBFLOAT__` symbol remapping to GCC soft-float helper names. Dependencies/integration: included via `milieu.h` by the emulator and softfloat sources. Risks/study notes: legacy portability header; the `__LIBFLOAT__` renames change symbol ABI substantially when enabled.
