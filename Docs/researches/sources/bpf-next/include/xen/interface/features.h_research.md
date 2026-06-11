# Research: sources/bpf-next/include/xen/interface/features.h

Source group: `group-003891-62dcb2fb1865`
Grouped report: `Docs/researches/groups/group-003891-62dcb2fb1865_research.md`

## `sources/bpf-next/include/xen/interface/features.h`
Purpose: defines Xen feature-bit indexes returned by `XENVER_get_features`, i.e. capability discovery rather than behavior. Important symbols are `XENFEAT_*` flags for page-table, descriptor-table, physmap, HVM, grant-table, Dom0, ARM SMCCC, and direct-mapped behavior, plus `XENFEAT_NR_SUBMAPS 1`; integration is as a stable guest/hypervisor ABI bitmap. Risks/study notes: numeric values are ABI-stable, `XENFEAT_grant_map_identity` is explicitly deprecated/commented out, and direct-mapped fallback rules matter because older Xen may set neither `XENFEAT_direct_mapped` nor `XENFEAT_not_direct_mapped`.
