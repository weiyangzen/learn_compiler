# Research: sources/bpf-next/drivers/gpu/ipu-v3/ipu-vdi.c

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-vdi.c`
- Purpose: implements the VDI (video deinterlacer) block: field-order selection, motion mode selection, frame-size/pixel-format programming, and module refcount enablement.
- Important symbols: `struct ipu_vdi`, registers `VDI_FSIZE`/`VDI_C`, field-order bits (`VDI_C_TOP_FIELD_*`), motion-selection bits, burst/watermark constants, exported APIs `ipu_vdi_set_field_order`, `ipu_vdi_set_motion`, `ipu_vdi_setup`, `ipu_vdi_enable/disable/get/put/init`.
- Dependencies: V4L2 field/std enums and media bus pixel formats are used implicitly via included headers from `ipu-prv.h` / public IPU headers.
- Integration role: one global VDI instance is attached to `ipu->vdi_priv`; clients fetch it via `ipu_vdi_get()` rather than allocating channels.
- Risks: `ipu_vdi_setup` ORs new format/burst bits into `VDI_C` without clearly clearing all prior format/burst fields first; repeated reconfiguration may preserve stale bits unless hardware encoding makes that harmless. `ipu_vdi_put` is a no-op, so no ownership tracking exists.
- Study notes: compare `ipu_vdi_setup` against reset-state assumptions and callers to see whether the register is always freshly initialized before setup.
