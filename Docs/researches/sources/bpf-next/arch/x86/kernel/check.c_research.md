# Research: sources/bpf-next/arch/x86/kernel/check.c

Source group: `group-000923-a33962e94028`
Grouped report: `Docs/researches/groups/group-000923-a33962e94028_research.md`

## `sources/bpf-next/arch/x86/kernel/check.c`
- Purpose: optional low-memory corruption detector for BIOS/firmware-induced scribbles in the first 64 KiB-ish of RAM.
- Important symbols/configuration: early params `memory_corruption_check`, `memory_corruption_check_period`, `memory_corruption_check_size`; `setup_bios_corruption_check()`, `check_for_bios_corruption()`, delayed work `bios_check_work`, `device_initcall(start_periodic_check_for_corruption)`.
- Dependencies: memblock free-range iteration and reservation, workqueues, `__va/__pa`, configurable default from `CONFIG_X86_BOOTPARAM_MEMORY_CORRUPTION_CHECK`.
- Integration role: reserves low free memory, zero-fills it, then periodically scans for nonzero corruption patterns after boot.
- Risks: only scans reserved free areas, not arbitrary low memory; clamped to `MAX_SCAN_AREAS`; detection is destructive in the sense it zeroes corrupted words after logging them.
- Study notes: boot-time flow is reserve-and-mark via `setup_bios_corruption_check()`, then runtime periodic polling via delayed work.
