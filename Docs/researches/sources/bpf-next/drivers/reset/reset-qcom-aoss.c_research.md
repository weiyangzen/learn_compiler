# Research: sources/bpf-next/drivers/reset/reset-qcom-aoss.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-qcom-aoss.c`
Purpose: Qualcomm AOSS reset controller for subsystem restart lines on SDM845-class hardware.

Important symbols/configuration: `sdm845_aoss_resets[]` maps reset IDs to register offsets; assert and deassert write literal `1`/`0` and sleep 200–300 µs to cover six 32 kHz cycles; `.reset` is assert then deassert.

Dependencies/integration: Platform MMIO driver using OF match data for the per-SoC reset table; devm-registered provider with dense 1-cell IDs.

Risks/study notes: No status implementation is provided, so consumers only get control operations. Timing is fixed and hard-coded from the always-on clock domain assumption.
