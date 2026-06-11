# Research: sources/bpf-next/drivers/staging/vme_user/vme.h

Source group: `group-003352-6cc6240bd3ad`
Grouped report: `Docs/researches/groups/group-003352-6cc6240bd3ad_research.md`

## `sources/bpf-next/drivers/staging/vme_user/vme.h`
- Public VME framework header: defines capability bitmasks, public driver/device/resource structs, and the exported function surface for resource management, DMA, IRQs, location monitors, and bus/slot queries.
- Important symbols/config: address-space flags (`VME_A16`..`VME_USER4`), cycle flags (`VME_SCT`..`VME_DATA`), data widths (`VME_D8`..`VME_D64`), DMA route/pattern flags, `struct vme_resource`, `struct vme_dev`, and `struct vme_driver`. `VME_NUM_STATUSID` fixes interrupt vector space at 256, and `VME_MAX_BRIDGES` is tied to the width of `unsigned int`.
- Dependencies/integration: included by the core, bridge drivers, and the user driver. Risks/study notes: the API is intentionally bitmask-heavy, so callers must request subsets that match bridge capability masks exactly; `VME_A64_MAX` is written as `0x10000000000000000ULL`, which is not representable in 64 bits and is only safely handled because `vme_check_window()` special-cases A64 instead of comparing against the macro.
