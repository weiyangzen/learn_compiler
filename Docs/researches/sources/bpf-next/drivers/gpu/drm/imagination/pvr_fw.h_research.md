# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw.h

Source group: `group-001697-ef3c2a5b58fc`
Grouped report: `Docs/researches/groups/group-001697-ef3c2a5b58fc_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw.h`
- Purpose: shared firmware API and data model for all firmware processor variants.
- Important symbols/configuration: `struct pvr_fw_object`, `struct pvr_fw_defs` processor vtable, `struct pvr_fw_mem` allocation inventory, `struct pvr_fw_device` global firmware state, and helper inlines for vmap/vunmap, DMA/FW address lookup, and object size.
- Dependencies: ties together firmware info, trace state, GEM, DRM MM, and processor-specific definitions.
- Integration role: defines the abstraction boundary used by `pvr_fw.c` and the architecture-specific backends. `pvr_fw_defs` is the key polymorphic interface for mapping, address encoding, wrapper init, IRQ handling, and image processing.
- Risks: header comment on `fw_mm_node` says `@pvr_obj->lock` must be held, but implementation uses `fw_mm_lock`; lifetime of `fwif_*` CPU mappings must match create/map conventions exactly.
- Study notes: if tracing control flow, start from `pvr_fw_init()`, then inspect the `pvr_fw_defs` methods for the active processor type. This header also shows which objects persist across hard reset via init callbacks and no-clear flags.
