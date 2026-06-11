# Research: sources/bpf-next/arch/arm/lib/ucmpdi2.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/ucmpdi2.S`
Implements unsigned 64-bit compare helpers `__ucmpdi2` and AEABI `__aeabi_ulcmp`, returning either libgcc-style class values (`0/1/2`) or signed compare results (`-1/0/1`). It is simple compiler-runtime support code.
