# Research: sources/bpf-next/arch/mips/kernel/smp-bmips.c

Source group: `group-000789-40a9e770d821`
Grouped report: `Docs/researches/groups/group-000789-40a9e770d821_research.md`

## `sources/bpf-next/arch/mips/kernel/smp-bmips.c`
- Purpose: SMP bring-up, IPI delivery, CPU hotplug, reset-vector relocation, and CPU-specific setup for Broadcom BMIPS cores.
- Important symbols: `bmips_smp_setup()`, `bmips_prepare_cpus()`, `bmips_boot_secondary()`, `bmips_init_secondary()`, `bmips_smp_finish()`, BMIPS43xx/5000 IPI helpers, `play_dead()`, `bmips_ebase_setup()`, `bmips_cpu_setup()`, and exported `plat_smp_ops` instances `bmips43xx_smp_ops`/`bmips5000_smp_ops`.
- Configuration/platform split: `CONFIG_SMP` encloses most boot/IPI logic; `CONFIG_HOTPLUG_CPU` adds offlining and warm restart; CPU model switches (`CPU_BMIPS4350`, `4380`, `5000`, etc.) select register programming and IPI semantics.
- Dependencies/integration: plugs into generic MIPS SMP core through `plat_smp_ops`; depends heavily on BMIPS CP0/GCR registers, boot vectors in assembly, hazard helpers, cache/TLB flush routines, and `board_ebase_setup`.
- Risks: hardware sequencing is sensitive: reset vector writes, CBR/GCR register ordering, hotplug WAIT-loop wakeup, and race-prone 43xx IPIs guarded by `ipi_lock`; incorrect CPU type assumptions can hang boot.
- Study notes: this file mixes architectural SMP policy with SoC-specific reset/interrupt plumbing; the reset-vector relocation half is also relevant on some UP systems.
