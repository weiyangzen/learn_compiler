# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v5.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v5.h`
Purpose: V5 generic TX/RX lane map with further expansion of TX lane modes and some added DCC readback/control. Important TX symbols include BIST/PRBS, five lane-mode registers, DCC CMUX controls, debug/status, and legacy PWM gear registers marked later as UFS-specific; RX symbols cover rich UCDR/IDAC/DFE/adaptor/jitter/mode programming plus analog observation and status. Dependency/integration role: principal lane-level definition for V5 PHYs used across protocols. Risks/study notes: the trailing comment “Only for QMP V5 UFS ?” marks uncertainty in scope for the PWM gear defines, so these particular macros deserve validation before reuse.
