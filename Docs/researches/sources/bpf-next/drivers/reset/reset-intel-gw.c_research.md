# Research: sources/bpf-next/drivers/reset/reset-intel-gw.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-intel-gw.c`
Purpose: Intel gateway/RCU reset controller with optional legacy status-bit encoding and restart support.

Important symbols/configuration: Reset IDs pack request register offset, request bit, and optionally a distinct status bit using `FIELD_PREP`; `intel_set_clr_bits()` updates the request bit then polls the status register; `intel_reset_soc` distinguishes legacy 3-cell encoding from newer 2-cell encoding.

Dependencies/integration: Platform driver maps MMIO through regmap, reads `intel,global-reset` for reboot configuration, registers restart handler, and uses custom OF translation.

Risks/study notes: Provider `nr_resets` is never assigned in the visible probe path, so `intel_reset_xlate()` does not have a dense-range guard to consult anyway. The real consumer ABI is the encoded cells, not a flat count.
