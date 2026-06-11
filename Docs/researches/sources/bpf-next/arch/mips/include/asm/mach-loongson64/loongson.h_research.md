# Research: sources/bpf-next/arch/mips/include/asm/mach-loongson64/loongson.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/loongson.h`
Purpose: core platform header for Loongson64, spanning firmware mode, system configuration struct, reboot hooks, DTB/LEFI env init, IRQ dispatch, MMIO/PCI/ICU register maps, per-package config/temp/freq arrays, and many resource constants. It integrates almost every machine-level subsystem on Loongson64. Risks/study: much like the 2EF header, this is dense low-level ABI; global state such as `loongson_sysconf` drives several address constants at runtime.
