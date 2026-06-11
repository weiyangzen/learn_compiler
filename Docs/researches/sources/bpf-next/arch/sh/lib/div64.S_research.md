# Research: sources/bpf-next/arch/sh/lib/div64.S

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/lib/div64.S`
- Purpose: assembly implementation of 64-bit by 32-bit unsigned division quotient helper.
- Important symbols: `__xdiv64_32` splits high/low words by endianness, conditionally pre-divides high half, then runs 32 `div1` iterations for each stage.
- Dependencies/integration: backing routine for `__div64_32()` wrapper.
- Risks/study notes: endian register packing matters; quotient is returned across `r0/r1` layout depending on build endianness.
