# Research: sources/bpf-next/tools/include/uapi/linux/neighbour.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/neighbour.h`
Purpose: rtnetlink neighbor/FDB UAPI, including neighbor entries, cache states/flags, table configuration, and FDB extension attributes. Important symbols are `struct ndmsg`, `NDA_*` attributes, `NTF_*` and `NUD_*` flags/states, `nda_cacheinfo`, neighbor-table structs/enums (`ndt_stats`, `NDTPA_*`, `ndtmsg`, `ndt_config`, `NDTA_*`), and FDB extension enums (`NFEA_*`); dependencies are `linux/types.h` and `linux/netlink.h`. Integration role: this file defines both per-entry neighbor messages and multi-message neighbor table configuration dumps. Risks/study notes: state/flag semantics are heavily comment-defined, especially for bridge FDB cases and externally managed entries, and attribute meaning differs between entry messages and table messages.
