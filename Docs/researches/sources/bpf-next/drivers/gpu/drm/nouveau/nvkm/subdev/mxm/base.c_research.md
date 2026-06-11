# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mxm/base.c

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mxm/base.c`
- Purpose: MXM subsystem constructor and shadow-ROM/ACPI/WMI retrieval of MXMS tables.
- Important symbols: `mxm_shadow_rom_fetch()`, `mxm_shadow_rom()`, optional `mxm_shadow_dsm()` and `mxm_shadow_wmi()`; `_mxm_shadow[]` orders probe methods; `nvkm_mxm_new_()` reads VBIOS MXM table, loads MXMS, validates it, and sets `MXM_SANITISE_DCB` based on `NvMXMDCB`.
- Dependencies: BIOS MXM/DDC helpers, I2C bus lookup, ACPI DSM/WMI APIs, `mxms_valid()/foreach()`.
- Integration role: common MXM discovery stage before any board-specific interpretation like DCB sanitization.
- Risks: version handling is firmware-dependent and probe-order sensitive; failed validation silently falls back to “nothing to do” unless compile-time dead code is re-enabled.
