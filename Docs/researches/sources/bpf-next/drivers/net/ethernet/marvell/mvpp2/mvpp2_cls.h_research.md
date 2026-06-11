# Research: sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/mvpp2_cls.h

Source group: `group-002528-a6e8a8719d90`
Grouped report: `Docs/researches/groups/group-002528-a6e8a8719d90_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/mvpp2_cls.h`
- Purpose: classifier/RSS constants, field IDs, flow ID layouts, indexing macros, C2 action encodings, and prototypes shared by classifier, parser, main driver, and debugfs.
- Important symbols: HEK option bits such as `MVPP22_CLS_HEK_OPT_IP4SA`; engine enum `mvpp2_cls_engine`; `struct mvpp2_cls_c2_entry`, `mvpp2_cls_flow`, `mvpp2_cls_flow_entry`, `mvpp2_cls_lookup_entry`; flow-table index macros like `MVPP2_CLS_FLT_HASH_ENTRY()` and per-port C2 index macros like `MVPP22_CLS_C2_RSS_ENTRY()`.
- Integration role: defines the software view of the classifier hardware. The indexing macros are central: they partition the flow table into per-flow, per-port, RSS, and RFS slices, and they partition the C2 TCAM into per-port ranges plus RSS/default entries.
- Dependencies: includes `mvpp2.h` and `mvpp2_prs.h`, so it bridges parser result-info, classifier flow IDs, and the device/port types.
- Risks: the iteration macros (`for_each_cls_flow_id*`) depend on `cls_flows[]` entries for the same `flow_id` being contiguous; changing table order in the `.c` file without preserving grouping would break logic subtly.
- Study notes: this header is the key to decoding the table arithmetic in `mvpp2_cls.c`. Follow the macros before reading the implementation so the various `index` calculations make sense.
