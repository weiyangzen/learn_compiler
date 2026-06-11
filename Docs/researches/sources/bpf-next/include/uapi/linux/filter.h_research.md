# Research: sources/bpf-next/include/uapi/linux/filter.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/filter.h`
- Purpose: classic socket filter / cBPF UAPI.
- Important symbols: `struct sock_filter`, `struct sock_fprog`, helper initializer macros `BPF_STMT`/`BPF_JUMP`, `BPF_MEMWORDS`, and ancillary-data offsets `SKF_AD_*`, `SKF_NET_OFF`, `SKF_LL_OFF`.
- Dependencies/integration/risk: includes `<linux/bpf_common.h>` and types/compiler headers; this is ABI for `SO_ATTACH_FILTER`-style filters, not modern eBPF program loading. Negative-offset ancillary access is a notable compatibility convention.
