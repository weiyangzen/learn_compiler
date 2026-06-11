# Research: sources/bpf-next/drivers/iio/health/Kconfig

Source group: `group-001945-c3f2f35007cc`
Grouped report: `Docs/researches/groups/group-001945-c3f2f35007cc_research.md`

## `sources/bpf-next/drivers/iio/health/Kconfig`
Purpose: Kconfig menu for health-sensor drivers, specifically heart-rate/pulse-oximeter devices in this subset.
Important configuration: symbols for `AFE4403`, `AFE4404`, `MAX30100`, and `MAX30102` with transport dependencies and selected IIO/regmap buffer helpers.
Integration role: controls module build and feature inclusion for the health subtree.
Risks/study notes: help text exposes module names that users expect; menu nesting separates heart-rate monitors from the broader IIO tree.
