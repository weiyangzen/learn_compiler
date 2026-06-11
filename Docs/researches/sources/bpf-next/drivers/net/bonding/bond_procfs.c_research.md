# Research: sources/bpf-next/drivers/net/bonding/bond_procfs.c

Source group: `group-002354-129974be30df`
Grouped report: `Docs/researches/groups/group-002354-129974be30df_research.md`

## `sources/bpf-next/drivers/net/bonding/bond_procfs.c`
- Purpose: implements `/proc/net/bonding/<bond>` seq_file output for human-readable bond status and slave status.
- Important symbols: `bond_info_seq_ops` drives iteration over slaves under RCU; `bond_info_show_master()` prints bond-wide configuration/state; `bond_info_show_slave()` prints per-slave link, queue, and 802.3ad details.
- Dependencies: procfs/seq_file APIs, `pde_data()` to recover `struct bonding *`, RCU-protected slave traversal, bonding option lookup helpers (`bond_opt_get_val()`), and 802.3ad helpers such as `__bond_3ad_get_active_agg_info()`.
- Integration role: read-only observability surface for admins and scripts. It mirrors fields configured by `bond_options.c` and exposed by sysfs, with extra privileged 802.3ad detail gated by `capable(CAP_NET_ADMIN)`.
- Risks: output is mode-sensitive and capability-sensitive, so parsers must tolerate missing sections/fields. Many displayed delays are derived values (`stored_multiplier * miimon`), not raw stored counters.
- Study notes: this file is useful as a summary of which `bond->params` fields matter operationally; it also shows which internal values are considered stable enough to expose.
