# Research: sources/bpf-next/drivers/staging/nvec/nvec_power.c

Source group: `group-003342-c9f9c30c70ee`
Grouped report: `Docs/researches/groups/group-003342-c9f9c30c70ee_research.md`

## `sources/bpf-next/drivers/staging/nvec/nvec_power.c`
- Purpose: NVEC power-supply child driver exposing AC status and battery data through the power_supply subsystem, with polling plus notifier-driven updates.
- Key symbols: `struct nvec_power`, `struct bat_response`, `nvec_power_notifier()`, `nvec_power_bat_notifier()`, `nvec_power_poll()`, probe/remove paths, `nvec_psy_desc` and `nvec_bat_psy_desc`.
- Dependencies/integration: two MFD child instances are distinguished by `pdev->id` (`AC` and `BAT`); they share global `nvec_psy`/`nvec_bat_psy` handles and receive EC updates through the notifier chain.
- Risks: AC/battery `power_supply *` pointers and polling `counter` are global, so multi-instance scalability is poor; string responses copy `res->length - 2` bytes into fixed 30-byte buffers without visible bounds checks here; polling comments note that querying too much at once overloads the EC.
- Study notes: manufacturing/static battery data is primed by `get_bat_mfg_data()`, while runtime values are round-robined every 5 seconds.
