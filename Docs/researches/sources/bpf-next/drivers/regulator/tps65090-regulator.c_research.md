# Research: sources/bpf-next/drivers/regulator/tps65090-regulator.c

Source group: `group-003133-cc117772833c`
Grouped report: `Docs/researches/groups/group-003133-cc117772833c_research.md`

## `sources/bpf-next/drivers/regulator/tps65090-regulator.c`
Purpose: TPS65090 PMIC regulator driver covering fixed DCDCs/LDOs and FET switches, including retry-heavy FET enable sequencing and optional external GPIO control for DCDCs. Important symbols are `tps65090_try_enable_fet()`, `tps65090_fet_enable()`, `tps65090_reg_set_overcurrent_wait()`, DT parsing of `ti,enable-ext-control` and `ti,overcurrent-wait`, and the static descriptor table with distinct ops per rail type. Dependencies/integration: platform child of the TPS65090 MFD, regmap-backed regulator core, OF regulator matching, GPIO descriptors for external control. Risks/study notes: FET failures trigger `WARN_ON(1)` after retries; `tps65090_ext_control_ops` and `tps65090_ldo_ops` are empty, so externally controlled rails rely on core GPIO gating and LDOs are effectively fixed always-on abstractions.
