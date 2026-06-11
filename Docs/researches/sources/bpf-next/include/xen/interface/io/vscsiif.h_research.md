# Research: sources/bpf-next/include/xen/interface/io/vscsiif.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/interface/io/vscsiif.h`
- Purpose: public Xen pvSCSI wire-format header. It documents XenStore negotiation keys and defines the request/response ABI carried over a Xen ring.
- Important symbols: `VSCSIIF_ACT_*` action codes, `VSCSIIF_SG_TABLESIZE` (26 direct SG entries), `VSCSIIF_SG_GRANT` bit in `nr_segments`, fixed-size `struct vscsiif_request` and `struct vscsiif_response`, result-decoding macros like `XEN_VSCSIIF_RSLT_HOST(x)`.
- Dependencies/integration: includes `ring.h` and `grant_table.h`; ends with `DEFINE_RING_TYPES(vscsiif, ...)`, so backend/frontend code depends on these exact struct sizes and field ordering.
- Risks: ABI is size-sensitive and explicitly tied to older Linux values (`VSCSIIF_MAX_COMMAND_SIZE`, sense size). `nr_segments` multiplexes count and indirection flag, so parsing mistakes can corrupt SG handling. XenStore feature `feature-sg-grant` changes interpretation of `seg[]`.
- Study notes: read this as protocol spec first, especially the XenStore examples and the direct-vs-indirect SG rules.
