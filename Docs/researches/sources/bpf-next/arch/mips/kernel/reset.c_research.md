# Research: sources/bpf-next/arch/mips/kernel/reset.c

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/reset.c`
Purpose: Generic machine restart/halt/poweroff flow for MIPS with machine-specific callback hooks and a final low-power hang loop.

Important symbols/configuration: `_machine_restart`, `_machine_halt`, `pm_power_off`, `machine_restart`, `machine_halt`, `machine_power_off`, internal `machine_hang`.

Dependencies/integration: SMP stop path, generic reboot/power-off helpers, CP0 status interrupt masking, optional `cpu_wait`, timer compare clearing.

Risks: Final hang loop assumes masking/disabled interrupts are sufficient; fallback paths may still briefly re-enable interrupts through `cpu_wait`. Platform callbacks can override behavior before generic fallback.

Study notes: `machine_hang()` is intentionally defensive and tries to stay in `wait` while suppressing timer wakeups.
