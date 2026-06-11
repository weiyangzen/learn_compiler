# Research: sources/bpf-next/include/uapi/linux/netfilter/x_tables.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/x_tables.h`
Purpose: common xtables match/target/counter ABI used by IPv4, IPv6, ARP, and bridge tables. Important symbols: `xt_entry_match`, `xt_entry_target`, `XT_ALIGN`, standard/error targets, counter structs, iteration macros; depends on basic types/const alignment helpers. Integration role: foundational binary layout for rules containing extension blobs; risks/study notes: alignment and `match_size`/`target_size` arithmetic are critical, and some structs embed kernel-only pointers that userspace must treat as opaque padding.
