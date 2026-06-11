# Research: sources/bpf-next/drivers/regulator/mt6358-regulator.c

Source group: `group-003127-87b8321f3f3f`
Grouped report: `Docs/researches/groups/group-003127-87b8321f3f3f_research.md`

## `sources/bpf-next/drivers/regulator/mt6358-regulator.c`
- Purpose: shared MediaTek regulator driver for MT6358 and MT6366 PMICs, handling many BUCK/LDO/fixed rails with a mix of linear, sparse pickable-range, and monitor-backed selector models.
- Important symbols/config: `struct mt6358_regulator_info` includes status, monitor VSEL, and BUCK mode metadata; `MT6358_*` and `MT6366_*` macro families build separate descriptor tables for the two PMIC variants; pickable-range LDOs use `linear_range_selectors_bitfield` tables to model sparse selector encodings.
- Dependencies/integration: plugs into the MT6397 core platform model, selects the descriptor table from `chip_id`, uses `mt6358_sync_vcn33_setting()` to collapse two hardware enable bits into one logical VCN33 regulator, then registers all rails.
- Risks/study notes: this file’s main complexity is sparse-selector LDO modeling and cross-variant sharing. The VCN33 synchronization function changes live hardware state at probe so the regulator model stays consistent. `n_voltages` for pickable-range LDOs is computed mechanically as `ARRAY_SIZE(ranges) * 11`, so consumers must rely on the pickable-range helpers rather than assuming dense selectors.
