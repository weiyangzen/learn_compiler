# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_ccb.h

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_ccb.h`
Defines `struct pvr_ccb` and declares KCCB/FWCCB APIs. The struct couples FW objects, FW virtual addresses, command geometry, a mutex, and mapped control/data pointers; integration role is the core transport abstraction between host driver and firmware. Study note: comments make lock coverage explicit for `ctrl`/`ccb`, which is important because some helpers also rely on `READ_ONCE`/`WRITE_ONCE`.
