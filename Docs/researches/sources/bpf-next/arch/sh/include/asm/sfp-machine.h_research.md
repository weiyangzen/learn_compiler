# Research: sources/bpf-next/arch/sh/include/asm/sfp-machine.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/sfp-machine.h`
- Purpose/key symbols: Machine-dependent parameters for software floating point on SH: word sizes, mul/div helpers, NaN handling policy, denorm/exception flags, and endianness macros.
- Dependencies/integration/risks: Used by soft-float support; tightly coupled to generic soft-fp templates. Risk is arithmetic correctness and NaN-choice policy being architecture-defined here.
