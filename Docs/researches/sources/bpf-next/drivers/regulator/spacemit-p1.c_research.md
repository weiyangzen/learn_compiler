# Research: sources/bpf-next/drivers/regulator/spacemit-p1.c

Source group: `group-003132-4d4b891def3e`
Grouped report: `Docs/researches/groups/group-003132-4d4b891def3e_research.md`

## `sources/bpf-next/drivers/regulator/spacemit-p1.c`
- Purpose: regulator driver for the SpacemiT P1 PMIC, exposing 6 bucks, 4 ALDOs, and 7 DLDOs.
- Key symbols/config: one shared `p1_regulator_ops` with linear-range voltage listing and regmap-backed enable/set/get; macros derive register layout from simple 3-byte-per-rail spacing (`P1_ENABLE_REG()`), with separate selector masks/ranges for bucks and LDOs; comments document reserved selector values for sleep/suspend semantics but the driver itself only models normal voltage space.
- Dependencies/integration/risk notes: platform driver relies on parent PMIC-owned regmap by setting `config.dev = dev->parent` and not supplying `config.regmap`; integration is a plain registration loop over static descriptors; risk is descriptor-only modeling of special selector meanings, which may matter for suspend behavior outside this file.
