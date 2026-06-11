# Research: sources/bpf-next/drivers/net/ethernet/sfc/tc_conntrack.h

Source group: `group-002649-90fd07225ded`
Grouped report: `Docs/researches/groups/group-002649-90fd07225ded_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/tc_conntrack.h`
- Purpose: SR-IOV-gated conntrack data model and API declarations.
- Important symbols: `struct efx_tc_ct_zone` holds zone id, flowtable pointer, refcount, mutex, and list of CT entries; `struct efx_tc_ct_entry` carries cookie, 5-tuple-ish keys, NAT result fields, mark, counter, and zone linkage.
- Dependencies: includes `linux/refcount.h`, `nf_flow_table.h`, and `net_driver.h`.
- Integration role: defines the storage contract shared by conntrack implementation and any TC/MAE call sites.
- Risks: no non-SR-IOV stubs are provided beyond the whole block disappearing, so callers must be guarded appropriately.
- Study notes: `efx_tc_ct_entry` stores both IPv4 and IPv6 forms in one struct; actual lookup key semantics come from field ordering in the `.c` file, not from comments here.
