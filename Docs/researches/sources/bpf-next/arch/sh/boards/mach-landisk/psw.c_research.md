# Research: sources/bpf-next/arch/sh/boards/mach-landisk/psw.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-landisk/psw.c`
Purpose: push-switch device registration for power and three USL-5P buttons. Important symbols: `psw_irq_handler()` reads inverted `PA_STATUS`, schedules debounce when a configured bit is asserted, and clears IRQ status via `PA_PWRINT_CLR`; four `push-switch` platform devices share either `IRQ_POWER` or `IRQ_BUTTON`. Dependencies/integration: relies on the generic push-switch driver for user-visible behavior. Risks/study: all button interpretation depends on shared board status bits and shared IRQ lines; only press detection is visible here.
