# Research: sources/bpf-next/arch/powerpc/platforms/52xx/lite5200_sleep.S

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/52xx/lite5200_sleep.S`
Purpose: assembly half of Lite5200 deep-sleep, handling register save/restore, copying SRAM code, entering self-refresh, external power-off signaling, and wakeup restoration. Important symbols: `lite5200_low_power`, SRAM-resident `sram_code`, wakeup path `lite5200_wakeup`, helper routines `save_regs`, `restore_regs`, and `flush_data_cache`. Dependencies are specific SPR/HID/MSR semantics, `CONFIG_KERNEL_START`, global `tb_ticks_per_usec`, and shared `saved_sram`. Integration role: called from `lite5200_pm_enter()` to perform the transition Linux cannot express in C. Risks/study notes: comments document BDI/debugger interference and fragile MMU/cache sequencing; this is highly ABI-sensitive low-level code where even small reloc/layout changes matter.
