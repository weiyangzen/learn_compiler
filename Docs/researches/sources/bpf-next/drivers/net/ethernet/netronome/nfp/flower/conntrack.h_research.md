# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/conntrack.h

Source group: `group-002603-f7936d0db093`
Grouped report: `Docs/researches/groups/group-002603-f7936d0db093_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/conntrack.h`
- Purpose: declares conntrack offload state objects, merge bookkeeping, and public handlers.
- Important symbols/configuration:
  - `COMPARE_UNMASKED_FIELDS` macro is the core masked-conflict comparator used by merge checks.
  - `struct nfp_fl_ct_zone_entry` owns per-zone lists and merge tables.
  - `struct nfp_fl_ct_flow_entry`, `nfp_fl_ct_tc_merge`, `nfp_fl_nft_tc_merge`, `nfp_fl_ct_map_entry` encode the graph of logical and merged flows.
  - Limits: `NFP_MAX_RECIRC_CT_ZONES`, `NFP_MAX_ENTRY_RULES`, `NFP_FL_CT_NO_TUN`.
  - Flags: `NFP_FL_ACTION_DO_NAT`, `NFP_FL_ACTION_DO_MANGLE`.
- Dependencies:
  - Includes nf flow table APIs and flower `main.h`.
- Integration role:
  - Defines the shared in-memory model used throughout `conntrack.c` and exposed to the rest of flower code.
- Risks:
  - Comments document ownership/list membership heavily; code depends on those relationships being preserved.
  - `tun_offset` comment indicates sentinel semantics; misuse would leak tunnel allocations.
- Study notes:
  - Read the struct comments carefully before tracing `conntrack.c`; they explain the merge graph more clearly than the code alone.
