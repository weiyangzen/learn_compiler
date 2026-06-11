# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw.c

Source group: `group-001697-ef3c2a5b58fc`
Grouped report: `Docs/researches/groups/group-001697-ef3c2a5b58fc_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw.c`
- Purpose: central firmware manager: validate firmware image metadata, derive layout/device features, allocate/map FW memory, build boot/config structures, start/stop lifecycle support, and provide generic FW object allocation/mapping utilities.
- Important symbols/configuration: `FW_MAX_SUPPORTED_MAJOR_VERSION`, config heap layout (`PVR_ROGUE_FWIF_*_OFFSET`), `pvr_fw_validate()`, `layout_get_sizes()`, `pvr_fw_process()`, `pvr_fw_init()/pvr_fw_fini()`, `pvr_fw_structure_cleanup()`, and the `pvr_fw_object_*` family.
- Dependencies: relies on firmware metadata types from `pvr_fw_info.h`, processor-specific `pvr_fw_defs`, DRM MM for firmware VA allocation, GEM-backed FW objects, KCCB/FWCCB setup, trace setup, clock rate queries, and device feature/quirk parsing.
- Integration role: this is the hub between raw firmware binaries, per-architecture loaders (`meta/mips/riscv`), GPU VM mapping, and runtime recovery. Other subsystems consume FW objects created here and use cleanup/reset helpers during teardown and fault handling.
- Risks: many failure paths must unmap/destroy in strict order; `pvr_fw_object_destroy()` assumes the object is in the tracked list; `pvr_fw_object_destroy()` leaks intentionally if unmap fails; `pvr_wait_for_fw_boot()` busy-spins until timeout; layout validation checks section ranges but not overlap.
- Study notes: understand three layers separately: firmware image validation, firmware heap/object management, and runtime lifecycle. `pvr_fw_hard_reset()` is especially important because it replays each FW object’s init callback after zeroing unless `PVR_BO_FW_NO_CLEAR_ON_RESET` is set.
