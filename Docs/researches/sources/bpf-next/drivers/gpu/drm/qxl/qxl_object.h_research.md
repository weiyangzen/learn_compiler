# Research: sources/bpf-next/drivers/gpu/drm/qxl/qxl_object.h

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_object.h`
- Public BO helper header.
- Provides inline reserve/unreserve/size accessors and declares BO pin/map/ref APIs plus TTM-placement helpers.
- Integration role: lightweight interface used across command, display, image, release, and ioctl code.
- Study note: reserve path logs non-`-ERESTARTSYS` failures, which helps distinguish contention/restart from genuine BO state problems.
