# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_capture_types.h

Source group: `group-001836-9112b0721518`
Grouped report: `Docs/researches/groups/group-001836-9112b0721518_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_capture_types.h`
- Defines descriptor metadata used by the capture system rather than runtime captured values.
- Core types are `enum capture_register_data_type`, `struct __guc_mmio_reg_descr`, and `struct __guc_mmio_reg_descr_group`; together they describe offset, 32/64-bit packing, steering flags, masks, DSS tagging, and ownership/class/type grouping.
- Study note: understanding these descriptor structs makes the large static tables in `xe_guc_capture.c` much easier to follow.
