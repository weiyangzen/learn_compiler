# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vegam_smumgr.h

Source group: `group-001597-bc3fd4696467`
Grouped report: `Docs/researches/groups/group-001597-bc3fd4696467_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vegam_smumgr.h`
- Purpose: defines Vega M backend state, tuning constants, and power-tune/range-table metadata used by `vegam_smumgr.c`.
- Important symbols/config: `SMC_RAM_END`, DPM tuning shift constants and packed defaults, `struct vegam_pt_defaults`, `struct vegam_range_table`, and `struct vegam_smumgr`.
- Dependencies/integration: includes `smu75_discrete.h` and `smu7_smumgr.h`; `vegam_smumgr` stores the full SMU75 DPM image, AVFS-related range cache, and BIF-SCLK table.
- Risks/study notes: the packed tuning constants (`GraphicsDPMTuning_VEGAM`, `SclkDPMTuning_VEGAM`, etc.) are opaque but operationally important; changing them without decoding their field layout would be risky.
