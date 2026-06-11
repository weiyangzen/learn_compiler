# Research: sources/bpf-next/drivers/regulator/virtual.c

Source group: `group-003134-906e63c46c7f`
Grouped report: `Docs/researches/groups/group-003134-906e63c46c7f_research.md`

## `sources/bpf-next/drivers/regulator/virtual.c`
- Purpose: test/debug virtual consumer that exposes sysfs knobs for requested voltage, current limit, and operating mode on an arbitrary regulator.
- Key symbols/config: `virtual_consumer_data` tracks requested min/max uV/uA, cached mode, and `enabled`; `update_voltage_constraints()` and `update_current_limit_constraints()` apply constraints and opportunistically enable/disable the backing regulator; sysfs attributes include `min_microvolts`, `max_microvolts`, `min_microamps`, `max_microamps`, and `mode`.
- Integration, risks, study notes: depends on `devm_regulator_get()` and uses `"default"` as the DT supply name when probed from OF; this is explicitly non-production and prints a one-time warning banner; one shared `enabled` flag is used for both voltage and current workflows, so simultaneous use of both constraint families can interact in surprising ways.
