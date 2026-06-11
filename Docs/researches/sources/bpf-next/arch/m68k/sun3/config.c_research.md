# Research: sources/bpf-next/arch/m68k/sun3/config.c

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/m68k/sun3/config.c`
Purpose: early Sun-3 machine init, PROM/FPU enable, PMEG reservation, bootmem sizing, machine hook setup, timer init, and optional SCSI platform-device registration. Important symbols are `sun3_init`, `config_sun3`, `sun3_bootmem_alloc`, `sun3_sched_init`, and `sun3_platform_init`; dependencies include PROM vectors, control-register macros, IDPROM, intersil clock, and sun3 interrupt helpers. Risks: many hardcoded PMEG reservations and comments flagging suspicious memory accounting, so study memory_end/kernel subtraction behavior before trusting boot layout.
