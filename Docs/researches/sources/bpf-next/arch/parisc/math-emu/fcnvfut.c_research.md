# Research: sources/bpf-next/arch/parisc/math-emu/fcnvfut.c

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/math-emu/fcnvfut.c`
- Purpose: truncating floating-point to unsigned fixed-point conversions, parallel to `fcnvfu.c` but without rounding toward current mode.
- Important symbols/deps: same four `*_fcnvfut` entry points, same unsigned fixed-point helpers, and inexact reporting only as a trap/flag side effect. Risk/study notes: simpler than `fcnvfu.c`, but invalid handling for negative/overflow cases remains part of the ABI behavior.
