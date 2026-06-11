# Research: sources/bpf-next/net/dsa/trace.h

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/trace.h`
Purpose: tracepoint definition header for DSA address/VLAN hardware operations and refcount transitions.

Important symbols/configuration: `TRACE_SYSTEM dsa`, `DSA_DB_BUFSIZ`, helper declarations from `trace.c`, and several event classes: `dsa_port_addr_op_hw`, `dsa_port_addr_op_refcount`, `dsa_port_addr_del_not_found`, `dsa_vlan_op_hw`, `dsa_vlan_op_refcount`. Concrete events cover FDB/MDB add/delete, LAG FDB operations, VLAN add/delete, refcount bumps/drops, and not-found cases.

Dependencies/integration: depends on `<linux/tracepoint.h>`, DSA core types, `switchdev_obj_port_vlan`, and `refcount_t`. It uses the standard kernel trace include pattern with `TRACE_INCLUDE_PATH .` and `trace/define_trace.h`.

Risks: trace payload schemas are ABI-like for tracing consumers; changing field names/semantics has tooling impact. One `TP_printk` for VLAN ops omits `err` from the printed format even though it is stored in the entry.

Study notes: useful for understanding which DSA events the maintainers considered operationally important.
