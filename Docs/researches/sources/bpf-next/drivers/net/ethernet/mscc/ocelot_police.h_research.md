# Research: sources/bpf-next/drivers/net/ethernet/mscc/ocelot_police.h

Source group: `group-002599-37462a21dcdc`
Grouped report: `Docs/researches/groups/group-002599-37462a21dcdc_research.md`

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_police.h`
- Purpose: shared policer API/types for the Ocelot driver.
- Important symbols/config: `enum mscc_qos_rate_mode`, `struct qos_policer_conf`, prototypes for `qos_policer_conf_set()` and `ocelot_policer_validate()`.
- Dependencies/integration: included by flower/net code for police validation and by policing implementation for config structure sharing.
- Study notes: the struct explicitly models dual leaky bucket operation (`dlb`, `cf`, `cir/cbs`, `pir/pbs`), which matches the translation logic in `ocelot_police.c`.
