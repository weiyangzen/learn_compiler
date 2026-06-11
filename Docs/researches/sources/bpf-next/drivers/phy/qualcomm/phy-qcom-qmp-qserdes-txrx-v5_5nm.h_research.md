# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v5_5nm.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v5_5nm.h`
Purpose: very large V5 5nm TX/RX lane map with much finer per-rate tuning, calibration, margining, and backup/status exposure than plain V5. Important symbols include TX slew split into `SLEW_CNTL0/1`, RX per-rate fast-lock counts and gains, IVCM calibration, additional DFE taps, Vth calibration, extensive rate-specific mode words, margining controls/readbacks, QPI controls, and numerous status registers. Dependency/integration role: specialized lane definition for a distinct 5nm PHY layout, likely used where generic V5 is insufficient. Risks/study notes: this header is close in spirit to the V8 LALB file: large enough that automated table generation or careful review is preferable to ad hoc register writes.
