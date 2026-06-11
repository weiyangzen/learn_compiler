# Research: sources/bpf-next/drivers/net/phy/qcom/qcom.h

Source group: `group-002701-099c40b489b5`
Grouped report: `Docs/researches/groups/group-002701-099c40b489b5_research.md`

## `sources/bpf-next/drivers/net/phy/qcom/qcom.h`
- Purpose: shared Qualcomm PHY register/bit definitions, small structs, and helper prototypes.
- Important symbols: AT803x status/interrupt/debug register definitions, QCA808x cable-test and LED register encodings, WoL offsets, counter registers, `struct at803x_hw_stat`, `struct at803x_ss_mask`, and `struct qcom_phy_hw_stats`.
- Dependencies/integration: consumed by all Qualcomm PHY source files; function declarations map to exports from `qcom-phy-lib.c`.
- Risks: this header mixes multiple chip families in one namespace; correctness depends on each caller using only the relevant subset.
- Study notes: useful as the canonical map of vendor register space and as a quick guide to which helpers are meant to be cross-file API.
