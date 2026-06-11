# Research: sources/bpf-next/arch/sh/kernel/cpu/sh2a/opcode_helper.c

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/opcode_helper.c`
Determines whether an SH opcode is 16 or 32 bits by inspecting the first 16-bit word. `instruction_size()` special-cases `movi20`, `movi20s`, 32-bit `mov/fmov/movu`, and bit operations; trap/decoder code can use this to advance PC correctly over mixed-width instructions.
