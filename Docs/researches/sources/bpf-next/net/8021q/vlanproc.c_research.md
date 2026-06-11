# Research: sources/bpf-next/net/8021q/vlanproc.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/8021q/vlanproc.c`
- Purpose: `/proc/net/vlan` interface for legacy inspection of VLAN configuration and stats.
- Important symbols: `vlan_proc_init/cleanup()`, `vlan_proc_add_dev()`, `vlan_proc_rem_dev()`, seq ops for `config`, `vlandev_seq_show()`.
- Dependencies: procfs, seq_file, net namespaces, `vlan.h`.
- Integration role: exposes per-net summary listing plus one proc entry per VLAN device with counters and QoS map dumps.
- Risks: diagnostic-only, but device-specific proc entry name must not clash with literal `"config"`. Output reads RCU-protected egress map chains.
- Study notes: name-type strings mirror the legacy VLAN naming policy stored in `struct vlan_net`.
