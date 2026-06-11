# Research: sources/bpf-next/arch/sh/kernel/asm-offsets.c

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/asm-offsets.c`
Kbuild helper program emitting assembly-visible offsets/sizes for `thread_info`, hibernation `pbe`/`swsusp_arch_regs`, and SH sleep-state structures. It depends on `DEFINE()` macros from `<linux/kbuild.h>` and is part of the ABI between C structs and assembly entry/suspend code.
