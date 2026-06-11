# Research: sources/bpf-next/arch/sh/boards/mach-highlander/psw.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-highlander/psw.c`
Purpose: push-switch platform-device wrapper and shared IRQ handler for Highlander debug-board switches `s2`/`s3`/`s4`. Important symbols: `psw_irq_handler()` reads `PA_DBSW`, latches per-switch state via `push_switch_platform_info.bit`, schedules debounce timers, and clears IRQ status bits by writing `(0x7 << 12)` back. Dependencies/integration: depends on the generic `push-switch` driver to own debounce/state, and registers three devices from `module_init(psw_init)`. Risks/study: all three devices share one IRQ resource and one board status register; correct behavior relies on the generic driver’s shared-IRQ and timer logic.
