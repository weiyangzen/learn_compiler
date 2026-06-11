# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-lalb-v8.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-lalb-v8.h`
Purpose: very large V8 LALB lane/analog loopback/BIST register map covering TX, RX, calibration, DCC, CDR/KVCO/KP tuning, equalization, EOM, debug, and backup/RO buses. Important symbols span almost the entire physical lane feature set, from `BIST_*`, `TX*_DRV_LVL`, and `RX_MODE_RATE*_*` through `SIGDET_*`, `DFE_*`, `EOM_*`, and extensive status/debug readbacks. Dependency/integration role: this is a low-level lane block definition for complex V8 PHY calibration or PCIe Gen5-class tuning where generic TX/RX headers are insufficient. Risks/study notes: the sheer scope makes this header easy to misuse; many rate-specific registers differ only by suffix, so script-generated tables or careful audits are important.
