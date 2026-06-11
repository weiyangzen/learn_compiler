# Research: sources/bpf-next/arch/sh/kernel/reboot.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/reboot.c`
- Purpose: default SH `machine_ops` for restart/shutdown/poweroff/halt; restart disables IRQs, flushes global TLBs, triggers an address error, then falls back to watchdog reset or infinite sleep.
- Integration: exposes `machine_restart()`, `machine_shutdown()`, `machine_halt()`, `machine_power_off()`, and optional crash shutdown through the `machine_ops` table. Risk/study: restart logic is deliberately multi-stage because not all platforms support the same reset mechanism.
