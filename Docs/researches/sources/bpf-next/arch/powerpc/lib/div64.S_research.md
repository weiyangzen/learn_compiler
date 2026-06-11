# Research: sources/bpf-next/arch/powerpc/lib/div64.S

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/lib/div64.S`
Implements `__div64_32`, dividing a 64-bit unsigned dividend in memory by a 32-bit divisor and returning the remainder in `r3`. The algorithm does a high-word division when possible, then iteratively refines quotient chunks until the high word is reduced, finally handling the low 32-bit remainder. The comment’s precondition matters: it assumes the dividend’s high 32 bits are initially nonzero.
