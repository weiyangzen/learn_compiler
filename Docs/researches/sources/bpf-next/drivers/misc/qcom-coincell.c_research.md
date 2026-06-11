# Research: sources/bpf-next/drivers/misc/qcom-coincell.c

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/qcom-coincell.c`
- Purpose: DT-driven Qualcomm PMIC coin-cell charger configuration driver.
- Important symbols: `struct qcom_coincell`, register offsets `RSET/VSET/ENABLE`, mapping tables `qcom_rset_map` and `qcom_vset_map`, `qcom_coincell_chgr_config()`.
- Dependencies: parent regmap, OF properties `reg`, `qcom,rset-ohms`, `qcom,vset-millivolts`, `qcom,charger-disable`.
- Integration role: one-shot platform probe that programs PMIC registers and exits; no runtime interface.
- Risks: only exact property values from the small mapping tables are accepted. A bad DT `reg` base mainly surfaces as write failures. No persistent driver state is kept after probe.
- Study notes: configuration is write-only except for error handling; disabling skips all other parameter validation.
