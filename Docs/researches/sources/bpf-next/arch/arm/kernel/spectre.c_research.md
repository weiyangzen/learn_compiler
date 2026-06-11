# Research: sources/bpf-next/arch/arm/kernel/spectre.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/spectre.c`
- Purpose: sysfs reporting logic for Spectre v1/v2 mitigation state on ARM.
- Important symbols/config: `_unprivileged_ebpf_enabled()`, `spectre_v2_state`, `spectre_v2_methods`, `spectre_v2_update_state()`, `cpu_show_spectre_v1()`, `cpu_show_spectre_v2()`.
- Dependencies: BPF syscall config/sysctl state and spectre method enums from `asm/spectre.h`.
- Integration role: aggregates mitigation status/method across the system and formats user-visible strings for CPU vulnerability attributes.
- Risks: reporting downgrades v2 status to “Vulnerable” if unprivileged eBPF remains enabled even when a mitigation method exists.
- Study notes: v1 reporting is fixed text here; only v2 tracks dynamic state/method accumulation.
