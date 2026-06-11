# Research: sources/bpf-next/drivers/reset/reset-bcm6345.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-bcm6345.c`
Purpose: BCM6345 reset controller with active-low level bits and timed reset pulses.

Important symbols/configuration: `bcm6345_reset_update()` clears a bit to assert and sets a bit to deassert; `bcm6345_reset_reset()` asserts, sleeps 10–20 ms, deasserts, then sleeps again to let hardware become operational.

Dependencies/integration: Builtin platform driver with one 32-bit MMIO register and devm registration.

Risks/study notes: Uses `__raw_readl/__raw_writel`, so ordering is intentionally minimal. Long sleeps in reset are part of the API contract for this hardware.
