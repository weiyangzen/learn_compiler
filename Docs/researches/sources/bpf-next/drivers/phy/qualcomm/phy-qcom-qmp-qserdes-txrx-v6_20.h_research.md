# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v6_20.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v6_20.h`
Purpose: V6.20 PCIe TX/RX delta header. Important symbols include moved TX resistance/lane/emphasis registers and RX per-rate UCDR gains, IVCM calibration, DFE/adaptation controls, VGA/GM, EQ adaptor, signal detect, PHPRE, CTLE post-cal offset, Q-PI intrinsic bias, rate2/rate3 mode words, and backup control. Dependency/integration role: adds the V6.20-specific lane offsets needed by PCIe code paths. Risks/study notes: one symbol drops the `RX_` prefix in `QSERDES_V6_20_VGA_CAL_CNTRL1`, a naming inconsistency worth noting during grep or refactoring.
