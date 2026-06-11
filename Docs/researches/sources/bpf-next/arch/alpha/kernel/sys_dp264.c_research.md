# Research: sources/bpf-next/arch/alpha/kernel/sys_dp264.c

Source group: `group-000679-ca5b02064dc2`
Grouped report: `Docs/researches/groups/group-000679-ca5b02064dc2_research.md`

## `sources/bpf-next/arch/alpha/kernel/sys_dp264.c`
- Tsunami-family platform support for DP264, Monet, Webbrick, Clipper, and Shark: IRQ masking/affinity, SRM interrupt decoding, PCI routing tables, and per-board init hooks.
- Important symbols: `tsunami_update_irq_hw`, `dp264_irq_type`, `clipper_irq_type`, `dp264_device_interrupt`, `dp264_srm_device_interrupt`, `cpu_irq_affinity[]`, `dp264_map_irq`, `monet_map_irq`, `clipper_map_irq`, vectors `dp264_mv`, `monet_mv`, `webbrick_mv`, `clipper_mv`, `shark_mv`.
- Dependencies/integration: built on Tsunami CChip CSR access, SMP CPU masks, ISA bridge fixups, `SMC669_Init`, VGA/audio init helpers, and generic PCI hose data.
- Risks/study notes: IRQ numbers are derived from raw Tsunami DIR bits and differ across Clipper vs DP264; affinity handling only tracks four CPUs; SRM-reported vectors require non-obvious renumbering; board variants share a lot of code but differ in routing tables and init side effects.
