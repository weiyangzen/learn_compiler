# Research: sources/bpf-next/drivers/reset/reset-lpc18xx.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-lpc18xx.c`
Purpose: Reset Generation Unit driver for LPC18xx/43xx with special handling for self-deasserting resets and M0-core persistent reset lines.

Important symbols/configuration: Control and active-status registers are split across two banks; `lpc18xx_rgu_setclear_reset()` preserves current active M0 reset state by reading status and mirroring bits when writing control; `.reset` deasserts explicitly only for the two M0 reset IDs. Probe computes a hardware-dependent `delay_us` from two clocks.

Dependencies/integration: Needs MMIO plus two named clocks (`reg`, `delay`); registers a restart sys-off handler that writes core reset and waits.

Risks/study notes: The clock-derived delay calculation is a hardware quirk worth retaining when studying timing. Most resets are self-deasserting, so assert/deassert semantics are meaningful mainly for the internal M0 lines.
