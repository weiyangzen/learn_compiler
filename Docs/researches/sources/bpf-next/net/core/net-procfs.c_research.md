# Research: sources/bpf-next/net/core/net-procfs.c

Source group: `group-004049-efe89965231c`
Grouped report: `Docs/researches/groups/group-004049-efe89965231c_research.md`

## `sources/bpf-next/net/core/net-procfs.c`
- Purpose: implements per-netns `/proc/net` views for device stats and packet-type registration state.
- Important symbols/config:
  - `/proc/net/dev`: `dev_seq_*()` and `dev_seq_printf_stats()` format `rtnl_link_stats64`.
  - `/proc/net/softnet_stat`: `softnet_seq_*()` expose per-CPU softnet counters and queue lengths.
  - `/proc/net/ptype`: `ptype_seq_*()` iterate device-local, per-netns, and hashed global `packet_type` lists.
  - `/proc/net/dev_mcast`: `dev_mc_seq_*()` dumps multicast hardware addresses.
  - Registration is per network namespace via `dev_proc_ops` and `dev_mc_net_ops`.
- Dependencies:
  - `seq_file`, procfs helpers, RCU iteration over net devices and `packet_type` lists, `softnet_data`, wireless extension proc init/exit.
- Integration role: user-space observability surface for classic networking proc files; tied into namespace lifecycle with `register_pernet_subsys()`.
- Risks:
  - Mixed iteration domains in `ptype_seq_*()` are easy to misread: per-device `ptype_all`, per-netns `ptype_all`/`ptype_specific`, then global `ptype_base`.
  - Output formats are ABI-like text interfaces; field order changes would break consumers.
- Study notes:
  - `softnet_stat` deliberately prints CPU id as `seq->index` because offline CPUs are skipped.
  - `dev_seq_from_index()` uses ifindex-based walking rather than list position, so device churn semantics matter.
