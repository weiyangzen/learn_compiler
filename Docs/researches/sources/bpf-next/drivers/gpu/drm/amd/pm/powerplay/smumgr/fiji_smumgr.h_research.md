# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/fiji_smumgr.h

Source group: `group-001595-2a1f4ab43e92`
Grouped report: `Docs/researches/groups/group-001595-2a1f4ab43e92_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/fiji_smumgr.h`
- Purpose: declares Fiji-only backend state carried in `hwmgr->smu_backend`.
- Important symbols: `struct fiji_pt_defaults` holds a compact PowerTune default set; `struct fiji_smumgr` embeds `struct smu7_smumgr`, an in-memory `SMU73_Discrete_DpmTable`, ULV state, PM-fuse image, and a pointer to the selected defaults.
- Dependencies: tied directly to the SMU73 firmware ABI via `smu73_discrete.h`, and to common SMU7 management code via `smu7_smumgr.h`.
- Integration role: this header defines the memory layout that `fiji_smumgr.c` fills before uploading to SMC SRAM. Because the embedded members are firmware ABI structs, their size/layout matter for binary compatibility.
- Risks: the backend struct is large and contains firmware-facing tables by value, so accidental partial initialization or stale reuse would leak directly into uploaded SMC state.
- Study notes: the design mirrors the runtime phases in the C file: common SMU7 bookkeeping first, then fully materialized SMU73 tables ready for endian conversion and `smu7_copy_bytes_to_smc()`.
