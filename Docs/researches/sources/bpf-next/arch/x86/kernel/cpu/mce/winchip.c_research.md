# Research: sources/bpf-next/arch/x86/kernel/cpu/mce/winchip.c

Source group: `group-000925-303a7acfca65`
Grouped report: `Docs/researches/groups/group-000925-303a7acfca65_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/mce/winchip.c`
- Purpose: legacy WinChip C6 machine-check support.
- Important symbols: `winchip_machine_check()` and `winchip_mcheck_init()`.
- Dependencies/config: ancient-MCE path only; programs `MSR_IDT_FCR1` to enable WinChip-specific machine-check signaling.
- Integration role: selected by `__mcheck_cpu_ancient_init()` for Centaur/WinChip CPUs instead of modern MCA initialization.
- Risks/study notes: implementation is minimal and CPU0-centric in logging; like `p5.c`, it exists as a separate legacy path rather than integrating with modern banked MCA code.
