# Research: sources/bpf-next/drivers/regulator/mt6311-regulator.c

Source group: `group-003127-87b8321f3f3f`
Grouped report: `Docs/researches/groups/group-003127-87b8321f3f3f_research.md`

## `sources/bpf-next/drivers/regulator/mt6311-regulator.c`
- Purpose: simple I2C/regmap regulator driver for MediaTek MT6311, exposing one programmable buck (`VDVFS`) and one enable-only LDO (`VBIASN`).
- Important symbols/config: descriptors are created with `MT6311_BUCK` and `MT6311_LDO`; voltage range is fixed at 600000–1393750 uV in 6250 uV steps; probe validates the silicon revision using `MT6311_SWCID`.
- Dependencies/integration: relies on the private header for register/mask definitions, generic regmap regulator ops, OF/I2C matching, and direct registration of both regulators once the chip ID matches one of E1/E2/E3.
- Risks/study notes: intentionally minimal driver. There is no special DT parsing beyond standard regulator subnodes, and any unsupported chip ID aborts probe early.
