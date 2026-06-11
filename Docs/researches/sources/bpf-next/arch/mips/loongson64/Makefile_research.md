# Research: sources/bpf-next/arch/mips/loongson64/Makefile

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson64/Makefile`
Purpose: build manifest for Loongson-64 support. It always includes core bring-up pieces (`dma`, `setup`, `init`, `env`, `time`, `reset`, etc.) behind `CONFIG_MACH_LOONGSON64`, and conditionally layers SMP, NUMA, HPET, suspend, PCI quirks, CPUCFG emulation, and sysfs board info.
