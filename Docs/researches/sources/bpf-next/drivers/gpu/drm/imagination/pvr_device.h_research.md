# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_device.h

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_device.h`
Defines the central `struct pvr_device` and `struct pvr_file`, plus many utility macros and inline register/feature helpers. Important configuration/state includes feature/quirk/enhancement storage, FW and VM contexts, KCCB/FWCCB state, reset semaphore, queue lists, watchdog, power/reset/clock resources, and user-handle xarrays; helper macros expose feature values and packed BVNC handling, register I/O wrappers, cacheline rounding, and UAPI union-padding validation. Integration role is the cross-subsystem ABI of the driver itself. Risks: several helpers encode subtle invariants, especially reset-sem rules, KCCB lifetime fields, and `PVR_IOCTL_UNION_PADDING_CHECK()` alignment assumptions.
