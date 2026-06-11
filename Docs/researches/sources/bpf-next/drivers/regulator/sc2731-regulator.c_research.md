# Research: sources/bpf-next/drivers/regulator/sc2731-regulator.c

Source group: `group-003132-4d4b891def3e`
Grouped report: `Docs/researches/groups/group-003132-4d4b891def3e_research.md`

## `sources/bpf-next/drivers/regulator/sc2731-regulator.c`
- Purpose: Spreadtrum SC2731 regulator driver exposing 3 buck and 14 LDO rails via simple regmap-backed linear regulators.
- Key symbols/config: `SC2731_REGU_LINEAR` macro defines each rail with inverted enable semantics (`enable_is_inverted = true`, `enable_val = 0`); `sc2731_regulator_unlock()` writes `SC2731_WR_UNLOCK_VALUE` to `SC2731_PWR_WR_PROT` before registration; voltage ranges are fixed per descriptor from hardcoded register/mask constants.
- Dependencies/integration/risk notes: platform driver gets parent regmap via `dev_get_regmap()` and registers all rails in a loop; integration is minimal and there is no per-rail custom logic beyond descriptors; main risks are reliance on the one-time unlock write succeeding and the absence of fault/status handling despite many raw register definitions.
