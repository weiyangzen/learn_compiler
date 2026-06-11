# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_audio.h

Source group: `group-001390-8197f6519b8b`
Grouped report: `Docs/researches/groups/group-001390-8197f6519b8b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_audio.h`
- Purpose: register/field description header for DCE audio blocks plus the concrete `struct dce_audio` wrapper around generic `struct audio`.
- Important symbols/config: `AUD_COMMON_REG_LIST`, `AUD_COMMON_MASK_SH_LIST`, `struct dce_audio_registers`, `struct dce_audio_shift`, `struct dce_audio_mask`; these macros map ASIC-specific MMIO layouts into a common implementation.
- Integration role / risks / study notes: this is the ABI surface between per-ASIC register tables and `dce_audio.c`; study how `*_MASK_SH_LIST` and `*_REG_LIST` are instantiated elsewhere, and note that some fields exist only on newer ASICs (`DCCG_AUDIO_DTO2_USE_512FBR_DTO`).
