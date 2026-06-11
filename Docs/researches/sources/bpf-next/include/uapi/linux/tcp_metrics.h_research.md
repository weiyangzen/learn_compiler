# Research: sources/bpf-next/include/uapi/linux/tcp_metrics.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tcp_metrics.h`
Purpose: generic-netlink ABI for cached TCP metrics. Important symbols: family name/version, metric-index enum, attr enums for metrics/addresses/fast-open data, and get/delete command enums; depends on `<linux/types.h>`. Integration role: userspace inspects or removes per-destination TCP metric cache entries. Risks/study: one metric attribute name has the historical typo `REODERING`, which is ABI-visible and cannot be “fixed” numerically.
