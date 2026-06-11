# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/polaris10_smumgr.h

Source group: `group-001596-6f14eadbdbc9`
Grouped report: `Docs/researches/groups/group-001596-6f14eadbdbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/polaris10_smumgr.h`
Purpose: private Polaris10 SMU manager declarations and per-backend state.

Important symbols/configuration: `SMC_RAM_END` limits SRAM access. `struct polaris10_pt_defaults` defines PowerTune/BAPM default fields mirrored by the `.c` static dataset. `struct polaris10_range_table` caches computed SCLK transition frequency bounds. `struct polaris10_smumgr` extends `smu7_smumgr` with the live `SMU74_Discrete_DpmTable`, ULV settings, PM fuse table image, range table, selected default-set pointer, BIF SCLK table, and MC register table.

Dependencies: requires SMU74/SMU7 ABI headers and `pp_endian.h`; `NUM_SCLK_RANGE`, `SMU74_*` constants, and `pp_atomctrl_mc_reg_table` come from included headers.

Integration role: this is the concrete `hwmgr->smu_backend` payload for Polaris10. Other code downcasts `hwmgr->smu_backend` to this type to access staged firmware tables and offsets.

Risks: layout is firmware-ABI-sensitive because many helpers bulk-copy embedded structs into SMU memory. Any upstream struct definition change can silently alter transfer sizes or offsets.

Study notes: compare this struct with `smu7_smumgr` to see which state is generic firmware plumbing vs Polaris-specific table staging.
