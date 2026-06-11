# Research: sources/bpf-next/arch/sh/include/asm/suspend.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/suspend.h`
- Purpose/key symbols: SH-Mobile suspend/standby ABI. Defines saved-register structs, sleep notifier chains/priorities, self-refresh registration, low-level sleep data/register blocks, and mode flags (`SUSP_SH_*`).
- Dependencies/integration/risks: Integrates ptrace register layout, notifier chains, and optional cpuidle support. Risk is high because this header defines the state contract between C power-management code and assembly suspend/resume code.
