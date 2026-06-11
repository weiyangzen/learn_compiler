# Research: sources/bpf-next/drivers/regulator/qcom-labibb-regulator.c

Source group: `group-003129-268ded259fe4`
Grouped report: `Docs/researches/groups/group-003129-268ded259fe4_research.md`

## `sources/bpf-next/drivers/regulator/qcom-labibb-regulator.c`
- Purpose: Qualcomm LAB/IBB platform regulator driver with advanced OCP and short-circuit recovery workflows for PMI8998 display bias supplies.
- Important symbols: `struct labibb_regulator` stores per-rail state, IRQs, recovery counters, and delayed works; `qcom_labibb_set_ocp()` configures hardware OCP IRQ behavior; `qcom_labibb_ocp_*` and `qcom_labibb_sc_*` implement deferred recovery policies.
- Dependencies/integration: parent-provided regmap, child DT nodes `lab`/`ibb`, named IRQs `sc-err` and optional `ocp`, regulator core notifier chain, delayed workqueues, secure-access register writes for current-limit changes.
- Configuration behavior: DT callback parses `qcom,discharge-resistor-kohms` and `qcom,soft-start-us`; descriptors expose active discharge, pull-down, current-limit control, soft-start, and over-current protection hooks.
- Risks: probe error path uses `dev_err_probe(vreg->dev, ...)` before `vreg->dev` is assigned when `sc-err` is missing, which is a real bug. The recovery path also uses `BUG_ON()` after repeated fatal failures, which is intentionally aggressive hardware-protection behavior.
- Study notes: this is more than a register wrapper; it embeds policy for protecting downstream hardware and coordinating LAB/IBB as a coupled pair.
