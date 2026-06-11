# Research: sources/bpf-next/include/uapi/linux/pkt_cls.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/pkt_cls.h`
- Purpose/integration: central traffic-control classifier/action UAPI for netlink attributes, action IDs, classifier-specific attribute enums, and fixed binary layouts used by `tc` userspace and kernel qdisc/classifier modules.
- Key symbols/deps: depends on `linux/types.h` and `linux/pkt_sched.h`; defines generic action attrs (`TCA_ACT_*`), action result codes (`TC_ACT_*`), classifier flags, and many classifier-specific enums/structs such as `tc_police`, `tc_u32_sel`, `tcf_ematch_hdr`, and the large `TCA_FLOWER_*` key space.
- Risks/study notes: this file is ABI-dense and append-only in practice; many enums represent netlink attribute numbers, so ordering matters; variable-length structs (`keys[]`, `kcnts[]`) and bitfield-like flags require exact packing/endianness discipline; comments mark old compatibility IDs and deprecated/reusable values that tools must not reinterpret casually.
