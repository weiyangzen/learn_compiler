# Research: sources/bpf-next/include/linux/vhost_iotlb.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/vhost_iotlb.h`
Purpose: in-kernel IOTLB/range-map structure for vhost-style DMA translations. Important symbols: `vhost_iotlb_map`, `vhost_iotlb`, range add/delete/init/alloc/reset APIs, interval-tree iterators, map-free helper, permission bits. Dependencies: generic interval-tree macros, rb/list helpers. Integration role: shared map container for translating guest/device IOVAs to host addresses in vhost/vDPA paths. Risks: `start/last/size/addr` must stay consistent; permissions are simple bitmasks, so callers enforce policy; `VHOST_IOTLB_FLAG_RETIRE` affects lifecycle semantics not visible here. Study notes: maps are stored in both RB interval tree and linked list, enabling overlap queries and ordered traversal.
