# Research: sources/bpf-next/net/mpls/internal.h

Source group: `group-004100-357bc068870d`
Grouped report: `Docs/researches/groups/group-004100-357bc068870d_research.md`

## `sources/bpf-next/net/mpls/internal.h`
- Purpose: private MPLS shared definitions for route/nexthop layout, stats helpers, label decoding, and internal helper prototypes.
- Important symbols/config: `MAX_NEW_LABELS` limits userspace-provided outgoing label stacks; `LABEL_NOT_SPECIFIED` is `1 << 20`; `enum mpls_payload_type` distinguishes IPv4/IPv6/unspecified payload; `enum mpls_ttl_propagation` encodes default/enabled/disabled behavior.
- Layout: `struct mpls_route` stores route metadata plus inline `struct mpls_nh[]`; `MPLS_NH_VIA_OFF()` and `MPLS_NH_SIZE()` compute aligned storage for labels and `via` address blobs in the same allocation.
- Stats: `MPLS_INC_STATS_LEN` and `MPLS_INC_STATS` are architecture-sensitive, using `u64_stats_sync` on 32-bit and per-CPU atomics on wider systems.
- Dependencies: relies on `<net/mpls.h>`, RCU access to `dev->mpls_ptr`, and kernel MPLS label bit masks for `mpls_entry_decode()`.
- Integration role: ABI-relevant internal memory layout contract used heavily by `af_mpls.c` and tunnel/GSO helpers.
- Risks/study notes: the inline flexible-array packing is performance-friendly but easy to misuse; `for_nexthops`/`change_nexthops` macros hide pointer arithmetic; any layout change must preserve alignment assumptions used by route allocation and copy/update paths.
