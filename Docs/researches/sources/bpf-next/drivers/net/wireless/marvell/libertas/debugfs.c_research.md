# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/debugfs.c

Source group: `group-002824-759851a63809`
Grouped report: `Docs/researches/groups/group-002824-759851a63809_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/debugfs.c`
- Purpose: debugfs control/readout surface for Libertas, exposing device info, sleep params, host sleep, event subscription thresholds, and raw MAC/BBP/RF register access.
- Important symbols: `lbs_debugfs_init[_one]`, `lbs_debugfs_remove[_one]`, threshold helpers `lbs_threshold_read/write`, register access file ops, optional `PROC_DEBUG` debug state editor.
- Dependencies: debugfs, command helpers (`lbs_cmd_802_11_sleep_params`, `lbs_set_host_sleep`, `lbs_get_reg`, `lbs_set_reg`, subscribe-event command).
- Integration role: operator/developer tooling layered on top of the same firmware command path.
- Risks: exposes raw register write knobs and event configuration to privileged users; minimal validation beyond parse checks. `PROC_DEBUG` mode can poke arbitrary `struct lbs_private` fields listed in `items[]`.
- Study notes: TLV parsing for subscribed events is local and assumes firmware returns well-formed Marvell IE blocks.
