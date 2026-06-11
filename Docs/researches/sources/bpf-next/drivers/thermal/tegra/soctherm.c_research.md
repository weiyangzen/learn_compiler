# Research: sources/bpf-next/drivers/thermal/tegra/soctherm.c

Source group: `group-003366-96db6c9adcd2`
Grouped report: `Docs/researches/groups/group-003366-96db6c9adcd2_research.md`

## `sources/bpf-next/drivers/thermal/tegra/soctherm.c`
- Purpose/integration: Main Tegra SOCTHERM driver that initializes raw tsensors, computes and writes calibration, registers thermal zones per sensor group, programs hardware thermtrip/throttle behavior, exposes cooling devices for HW throttles, handles thermal and over-current IRQs, and supports debugfs plus suspend/resume.
- Key points/risks/study: Core structures are `tegra_soctherm`, `tegra_thermctl_zone`, and `soctherm_throt_cfg`; study the flows `tegra_soctherm_probe()`, `soctherm_init()`, `tegra_soctherm_set_hwtrips()`, IRQ threading, and the split between CCROC-backed vs direct pulse-skip programming. Risks: code assumes external SoC data tables are correct, OC IRQ infrastructure is global/static (`soc_irq_cdata`) rather than per-device, and failure paths after partial thermal/cooling registration mostly just disable clocks without explicit teardown.
