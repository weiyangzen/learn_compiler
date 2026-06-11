# Research: sources/bpf-next/drivers/vdpa/vdpa_user/iova_domain.h

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/vdpa_user/iova_domain.h`
Purpose: declarations and constants for the VDUSE IOVA/bounce domain.

Important symbols/configuration: `BOUNCE_MAP_SHIFT/SIZE/MASK/ALIGN` define the sub-page bounce granularity; `struct vduse_bounce_map` stores kernel/user bounce page pointers plus original physical address; `struct vduse_iova_domain` aggregates both IOVA allocators, IOTLB, bounce state, locks, file, and user-bounce mode flag.

Dependencies/integration: consumed by `iova_domain.c` and likely by the unseen `vduse_dev.o`.

Risks/study notes: the header makes clear the domain tracks two separate IOVA spaces (`stream_iovad` and `consistent_iovad`) and exposes bounce-page management as a first-class API, which is central to understanding the implementation.
