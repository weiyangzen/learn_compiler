# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_meta.h

Source group: `group-001697-ef3c2a5b58fc`
Grouped report: `Docs/researches/groups/group-001697-ef3c2a5b58fc_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_meta.h`
- Purpose: minimal META-specific public declaration.
- Important symbols/configuration: exposes `pvr_meta_cr_read32()` for reading META registers through the slave port.
- Dependencies: only forward-declares `struct pvr_device`.
- Integration role: consumed by start/stop code for META halt/debug checks during shutdown.
- Risks: tiny API surface, but it exposes hardware register access semantics that require polling/fencing discipline from the implementation.
- Study notes: this header matters mainly because `pvr_fw_stop()` needs META-specific state to decide whether to wait for Garten idle.
