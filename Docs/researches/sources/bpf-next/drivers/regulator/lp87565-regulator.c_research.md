# Research: sources/bpf-next/drivers/regulator/lp87565-regulator.c

Source group: `group-003125-7b0f05bc91fd`
Grouped report: `Docs/researches/groups/group-003125-7b0f05bc91fd_research.md`

## `sources/bpf-next/drivers/regulator/lp87565-regulator.c`
LP87565 family platform driver covering single-buck and multi-phase aggregated buck presentations depending on `dev_type`. Key symbols are the descriptor macro embedding `enable_val`, current-limit metadata, and ctrl2 register tracking; `lp87565_buck_set_ramp_delay()` encodes the slew-rate selection and then intentionally derates the reported `constraints->ramp_delay` by 15%. It depends on parent `struct lp87565` from the MFD, regmap helper ops, and device type gating in probe to decide which logical regulators to expose. Risks: aggregated rails such as `BUCK10`/`BUCK3210` reuse underlying BUCK0/2 register blocks with special enable masks, so descriptor correctness is critical; like LP873x it mutates `rdev->constraints` during runtime.
