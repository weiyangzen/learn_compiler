# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v8.h

Source group: `group-002981-db3f5d54df73`
Grouped report: `Docs/researches/groups/group-002981-db3f5d54df73_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v8.h`
- Purpose: V8-specific DP PHY offset header for newer AUX-less/LPFS-oriented DP blocks.
- Important symbols: `QSERDES_V8_DP_PHY_TSYNC_OVRD`, `...AUXLESS_CFG1`, `...LFPS_PERIOD`, `...LFPS_CYC`, `...AUXLESS_SETUP_CYC`, `...AUXLESS_SILENCE_CYC`, lane drive-level registers, and `...STATUS`.
- Dependencies/integration: used by V8 combo configurations and the V8 DP clock/bring-up path in `phy-qcom-qmp-combo.c`.
- Risks: `QSERDES_V8_DP_PHY_AUXLESS_SETUP_CYC` and `QSERDES_V8_DP_PHY_AUXLESS_SILENCE_CYC` are both defined as `0x0d8`, so the V8 driver writes two names to the same register; that may be intentional aliasing or a bad constant, but it is visibly ambiguous.
- Study notes: V8 adds more explicit per-link timing knobs than earlier headers, reflecting the extra programming in `qmp_v8_configure_dp_clocks()`.
