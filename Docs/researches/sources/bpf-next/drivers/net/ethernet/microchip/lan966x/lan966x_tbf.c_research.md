# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_tbf.c

Source group: `group-002591-dbc6573949f4`
Grouped report: `Docs/researches/groups/group-002591-dbc6573949f4_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_tbf.c`
- Purpose: token-bucket shaper offload for either the root port scheduler element or an individual queue scheduler element.
- Important symbols: `lan966x_tbf_add()` and `lan966x_tbf_del()`, root-vs-child queue selection through `qopt->parent`, scheduler-element index selection (`SE_IDX_PORT` / `SE_IDX_QUEUE`), and register programming of `QSYS_SE_CFG` plus `QSYS_CIR_CFG`.
- Dependencies/configuration: TC TBF offload API, hardware queue count `NUM_PRIO_QUEUES`, and QSYS scheduler registers.
- Integration role: invoked by `lan966x_tc_setup_qdisc_tbf()` to map Linux shaping requests onto LAN966X CIR/burst hardware settings.
- Risks/study notes: units are quantized to 100 kbps and 4 KiB, so exact user values are rounded; only queue IDs derived from `TC_H_MIN(parent) - 1` are accepted; the code disables AVB mode and selects frame mode `1`, so this is not a generic scheduler abstraction but a specific shaper profile.
