# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_drv.h

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_drv.h`
Shared UAPI-copy helper header. It declares generic copy helpers and builds a `_Generic`-based minimum-size table (`PVR_UOBJ_MIN_SIZE`) used by `PVR_UOBJ_GET/SET` and array variants, letting structs grow while enforcing a required prefix. Integration role is ABI-stable userspace marshalling. Risk/study note: every supported UAPI struct must be manually listed here; missing entries fail at compile time, while wrong “last mandatory field” choices silently weaken validation.
