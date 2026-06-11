# Research: sources/bpf-next/net/ethtool/phc_vclocks.c

Source group: `group-004059-949fef87abe9`
Grouped report: `Docs/researches/groups/group-004059-949fef87abe9_research.md`

## `sources/bpf-next/net/ethtool/phc_vclocks.c`
- Purpose: generic-netlink GET handler reporting PTP hardware clock virtual clock indices associated with a device.
- Important symbols: `phc_vclocks_prepare_data()` calls `ethtool_get_phc_vclocks()`, `phc_vclocks_fill_reply()` emits `NUM` and `INDEX`, and `phc_vclocks_cleanup_data()` frees the dynamic index array.
- Dependencies: `ethtool_get_phc_vclocks()` helper from elsewhere and standard ethnl request infrastructure.
- Integration role: simple read-only ethnl endpoint for time-sync related topology/introspection.
- Risks: returned array ownership is on this file; cleanup must match the allocator used by `ethtool_get_phc_vclocks()`. The function stores both count and pointer, so failure semantics matter.
- Study notes: one of the simplest handlers in the subset; useful as a baseline for the standard prepare/size/fill/cleanup lifecycle.
