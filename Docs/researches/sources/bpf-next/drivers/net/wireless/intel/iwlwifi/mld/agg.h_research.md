# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/agg.h

Source group: `group-002810-c4d2d501f377`
Grouped report: `Docs/researches/groups/group-002810-c4d2d501f377_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/agg.h`
Declares the BA reorder data structures and public APIs used by RX paths and BA lifecycle code. `struct iwl_mld_baid_data` is the critical layout: RCU-freed session state, per-queue reorder windows, cacheline-aware `entries[]`, timer metadata, and STA/TID/BAID mapping.

Its integration role is to provide the shared contract for `agg.c` and callers in the MLD RX path. Study note: the alignment/cacheline annotations are performance-motivated and affect memory sizing math in `agg.c`, so header and implementation must stay tightly paired.
