# Research: sources/bpf-next/drivers/net/ethernet/sfc/tc_counters.h

Source group: `group-002649-90fd07225ded`
Grouped report: `Docs/researches/groups/group-002649-90fd07225ded_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/tc_counters.h`
- Purpose: counter types, structs, and exported APIs for MAE counter support.
- Important symbols: `enum efx_tc_counter_type` mirrors firmware `MAE_COUNTER_TYPE_*`; `struct efx_tc_counter` stores firmware id, type, stats, generation, work item, and user list; `struct efx_tc_counter_index` is the refcounted cookie mapping.
- Dependencies: `mcdi_pcol.h` provides MAE type constants; `net_driver.h` supplies driver structs.
- Integration role: shared contract between counter management, conntrack, encap, and any flower-rule code using action counters.
- Risks: lifetime is nontrivial; users need to respect refcount and RCU assumptions baked into the `.c` implementation.
- Study notes: `extern const struct efx_channel_type efx_tc_channel_type;` indicates counter streaming is plumbed as a dedicated RX-capable driver channel.
