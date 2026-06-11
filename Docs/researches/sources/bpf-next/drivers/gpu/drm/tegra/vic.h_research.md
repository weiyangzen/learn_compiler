# Research: sources/bpf-next/drivers/gpu/drm/tegra/vic.h

Source group: `group-001811-7d7ea9cedbe5`
Grouped report: `Docs/researches/groups/group-001811-7d7ea9cedbe5_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/vic.h`
- Purpose: VIC register/method/firmware-layout definitions consumed by `vic.c`.
- Important symbols:
  - Methods: `VIC_SET_FCE_UCODE_SIZE`, `VIC_SET_FCE_UCODE_OFFSET`
  - Registers: `VIC_THI_STREAMID0/1`, `VIC_TFBIF_TRANSCFG`, `NV_PVIC_MISC_PRI_VIC_CG`
  - Bit helpers: `TRANSCFG_ATT()`, clockgating macros
  - Firmware offsets: `VIC_UCODE_FCE_HEADER_OFFSET`, `VIC_UCODE_FCE_DATA_OFFSET`, `FCE_UCODE_SIZE_OFFSET`
- Dependencies: internal-only macro header.
- Integration role: exposes the hardware programming constants needed for firmware boot and SID routing.
- Risks: firmware header offsets are hard-coded ABI assumptions; any firmware format drift would break `vic_boot()`/`vic_load_firmware()`.
- Study notes: this file is small but essential for understanding why `vic.c` parses firmware memory directly.
