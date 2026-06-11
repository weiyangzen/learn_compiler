# Research: sources/bpf-next/net/openvswitch/vport.c

Source group: `group-004121-ab47a604427d`
Grouped report: `Docs/researches/groups/group-004121-ab47a604427d_research.md`

## `sources/bpf-next/net/openvswitch/vport.c`
- Purpose: core vport subsystem for registering vport types, allocating/freeing vport objects, mapping names to ports, and handling upcall port ID arrays and packet ingress/egress.
- Important symbols: `ovs_vport_init/exit()`, `ovs_vport_add/del()`, `ovs_vport_alloc/free()`, `ovs_vport_set_upcall_portids()`, `ovs_vport_find_upcall_portid()`, `ovs_vport_receive()`, `ovs_vport_send()`.
- Dependencies: uses `datapath.h`, `vport.h`, `vport-internal_dev.h`, RCU, modules, net namespaces, and skb helpers.
- Integration role: central abstraction layer between datapaths and concrete vport implementations.
- Risks: module autoload path unlocks `ovs_mutex` to `request_module()` and signals retry via `-EAGAIN`; callers must handle that workflow. Upcall port IDs are RCU-replaced arrays sized from a netlink payload and bounded by `nr_cpu_ids`.
- Risks: send path enforces MAC protocol vs device type invariants and MTU checks; incorrect `mac_proto` handling drops packets silently except stats/logging.
- Study notes: ingress scrubs packets crossing net namespaces before flow extraction. Upcall destination selection uses skb hash modulo a reciprocal-divide precomputed size.
