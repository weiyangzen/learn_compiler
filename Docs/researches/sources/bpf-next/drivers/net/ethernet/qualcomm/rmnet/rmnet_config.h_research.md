# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_config.h

Source group: `group-002629-253c4859593a`
Grouped report: `Docs/researches/groups/group-002629-253c4859593a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_config.h`
Purpose: shared RMNET data structures and exported config helpers. Important symbols are `struct rmnet_endpoint`, `struct rmnet_port` with mux endpoint hash table and egress aggregation state, per-CPU stats structures, and `struct rmnet_priv` stored in virtual devices. Integration note: this header shows that aggregation and GRO are part of port/private state even though implementation lives in other files not shown.
