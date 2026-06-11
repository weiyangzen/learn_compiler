# Research: sources/bpf-next/drivers/irqchip/irq-brcmstb-l2.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-brcmstb-l2.c`
- Purpose: generic Broadcom STB level-2 controller for either latched edge-triggered or level-triggered variants, parameterized by register offsets and flow handler choice.
- Important symbols: `brcmstb_intc_init_params` encapsulates register layout; `brcmstb_l2_intc_data` tracks the single generic chip, status/mask offsets, wake capability, and saved mask.
- Core flow: chained handler computes `status & ~mask_status`, handles bad-parent cases when zero, dispatches each bit, and issues a write barrier before exiting so device clears are visible before parent ack.
- PM behavior: suspend/shutdown optionally save the current mask and program only `wake_active` lines; resume may ack stale edge interrupts then restore the saved mask through enable/disable registers.
- Integration: probe disables all interrupts, optionally clears retained wakeup status, creates a 32-line generic-chip domain, wires parent chaining, and conditionally enables parent wake.
- Risks/study notes: edge and level variants share most code, so register definitions in `init_params` are critical; bad-parent handling takes `desc->lock` directly; only 32 child lines are supported.
