# Research: sources/bpf-next/arch/sh/boards/mach-sh03/setup.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-sh03/setup.c`
Purpose: SH03 machine-vector, IRQ pin setup, heartbeat registration, and CF IDE resource remapping. Important symbols: `init_sh03_IRQ()` selecting `IRQ_MODE_IRQ`, `sh03_devices_setup()` remapping Area5 I/O and adjusting CF resource bases, and `mv_sh03`. Dependencies/integration: `pata_platform`, heartbeat, and optional RTC file live alongside this. Risks/study: like other PCC-based boards, CF access depends on a successful protected I/O remap.
