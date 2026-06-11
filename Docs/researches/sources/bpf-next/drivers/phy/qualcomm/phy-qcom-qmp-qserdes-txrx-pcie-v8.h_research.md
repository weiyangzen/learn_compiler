# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-pcie-v8.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-pcie-v8.h`
Purpose: V8 PCIe-specific TX/RX lane register subset, focused on offsets that differ from generic TXRX headers. Important TX symbols include lane mode, driver-emphasis enable, band select, rate-detect idle enable, post-thresholds, and rate-specific EQ RC filter controls; RX symbols cover rate-specific UCDR gains, PI controls, VGA calibration, RX mode tables, Q-PI intrinsic bias, EOM error limits, AUXDATA bins, Vth calibration, and GM calibration. Dependency/integration role: supplements V8 generic lane programming for PCIe-specific link rates and equalization behavior. Risks/study notes: this header mixes TX and RX in one namespace and many offsets are rate-specific, so programming tables must align with PCIe generation and path direction.
