# Research: sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/loongson.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/loongson.h`
Purpose: broad platform header for Loongson2EF systems, covering reboot/bootloader hooks, IRQ dispatch, memory/env init, PM, MMIO layout, PCI config registers, ICU bits, and optional address-window control. It exports many global symbols (`cpu_clock_freq`, `memsize`, `highmemsize`, PCI/ICU macros, address-window helpers), integrating machine setup, PCI, interrupts, and power management. Risks/study: this is a dense hardware catalog; direct register macros and address-window configuration are especially ABI-sensitive.
