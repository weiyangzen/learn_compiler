# Research: sources/bpf-next/arch/sh/kernel/cpu/sh2/entry.S

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh2/entry.S`
SH-2 exception/interrupt/syscall entry path. It detects user vs. kernel origin, switches to the kernel stack if needed, builds a register frame manually, dispatches exceptions/IRQs/traps, and restores context in `restore_all`; dependencies include generated offsets, `entry-common.S`, per-CPU mode/current-thread globals, and optional BIOS/SMP hooks. This is critical ABI code: frame layout must match `pt_regs`, ptrace, and signal logic exactly.
