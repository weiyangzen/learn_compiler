# Research: sources/bpf-next/drivers/reset/reset-brcmstb-rescal.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-brcmstb-rescal.c`
Purpose: Single-line reset controller for Broadcom SATA/PCIe RESCAL recalibration.

Important symbols/configuration: `.reset` sets `BRCM_RESCAL_START_BIT`, polls `BRCM_RESCAL_STATUS_BIT`, then clears start; custom `.of_xlate` always returns 0 so `#reset-cells = 0` works.

Dependencies/integration: Platform driver with one MMIO region; devm-registered reset provider exposing exactly one reset.

Risks/study notes: This is not a generic reset level control; it is a specialized recalibration trigger. Failure paths are surfaced with device error logs.
