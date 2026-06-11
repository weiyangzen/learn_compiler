# Research: sources/bpf-next/arch/x86/kernel/cpu/mtrr/mtrr.h

Source group: `group-000926-ec4cfeef7ae5`
Grouped report: `Docs/researches/groups/group-000926-ec4cfeef7ae5_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/mtrr/mtrr.h`
Private MTRR subsystem header defining change-mask bits, debug hooks, backend `struct mtrr_ops`, exported shared state, and internal helper declarations. It is the contract surface tying together `mtrr.c`, `generic.c`, cleanup, procfs, and legacy vendor backends. Important configuration detail: legacy hooks are only real on `CONFIG_X86_32`, while 64-bit builds stub them out. Study this file first when tracing control flow, because it shows which pieces are generic policy versus per-vendor mechanism.
