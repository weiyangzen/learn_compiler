# Research: sources/bpf-next/include/uapi/linux/netfilter/ipset/ip_set_bitmap.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/ipset/ip_set_bitmap.h`
- Purpose: Bitmap-type-specific ipset error codes.
- Important symbols/deps: Extends `IPSET_ERR_TYPE_SPECIFIC` with `IPSET_ERR_BITMAP_RANGE` and `IPSET_ERR_BITMAP_RANGE_SIZE`; depends on `ip_set.h`.
- Integration/risk/study notes: Small extension header; relevant when mapping kernel netlink errors back to set-type semantics.
