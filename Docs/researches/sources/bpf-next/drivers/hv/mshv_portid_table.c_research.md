# Research: sources/bpf-next/drivers/hv/mshv_portid_table.c

Source group: `group-001876-a250391d6f6f`
Grouped report: `Docs/researches/groups/group-001876-a250391d6f6f_research.md`

## `sources/bpf-next/drivers/hv/mshv_portid_table.c`
Purpose: global IDR-backed allocation/lookup/free for Hyper-V port IDs used in inter-partition communication, especially doorbells.

Important symbols/configuration: `PORTID_MIN`/`PORTID_MAX`; static global `port_table_idr`; `mshv_portid_alloc()`, `mshv_portid_free()`, and `mshv_portid_lookup()` provide allocation, teardown, and RCU-safe lookup. `mshv_port_table_fini()` drains remaining entries with `kfree_rcu()`.

Dependencies/integration: used by SynIC doorbell registration code. `struct port_table_info` comes from `mshv_root.h` and stores port type plus callback data for doorbells.

Risks: lifetime semantics differ between bulk cleanup (`kfree_rcu`) and single free (`synchronize_rcu(); kfree(info)`), so callers must not retain pointers. Global table means all partitions share one namespace.

Study notes: only doorbell payload is actively used in the visible code, but the union leaves room for message/event/monitor port types.
