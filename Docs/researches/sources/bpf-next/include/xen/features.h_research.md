# Research: sources/bpf-next/include/xen/features.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/xen/features.h`
Simple feature bitmap interface: `xen_setup_features`, global `xen_features[]`, and inline `xen_feature(flag)`. Integration is everywhere feature gates are needed; risk is low, but consumers must know flags index into a flat bit-expanded array rather than querying the hypervisor directly.
