# Research: sources/bpf-next/drivers/reset/reset-axs10x.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-axs10x.c`
Purpose: Synopsys AXS10x reset controller with pulse-only semantics.

Important symbols/configuration: Only `.reset` is implemented; `axs10x_reset_reset()` writes `BIT(id)` to the reset register, implying write-one-to-trigger behavior; supports 32 reset lines.

Dependencies/integration: Simple platform driver with one MMIO resource and devm registration.

Risks/study notes: No status/assert/deassert means consumers relying on level control will get framework `-ENOTSUPP`. The hardware contract is explicitly pulse-triggered.
