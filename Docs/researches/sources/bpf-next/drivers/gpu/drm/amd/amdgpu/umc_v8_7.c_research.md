# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v8_7.c

Source group: `group-001361-7c813125bbe8`
Grouped report: `Docs/researches/groups/group-001361-7c813125bbe8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v8_7.c`
Purpose: UMC v8.7 RAS backend with both live-register and cached ECC-info paths, plus direct UMC-address to retired-page conversion.

Important symbols/configuration: `umc_v8_7_channel_idx_tbl`, `get_umc_v8_7_reg_offset()`, `umc_v8_7_convert_error_address()` using `ADDR_OF_4KB_BLOCK/ADDR_OF_256B_BLOCK/OFFSET_IN_256B_BLOCK`, and CE/UE query helpers for both live and cached paths. Initialization and counter clearing operate on lower and higher chips via `GeccErrCntCsSel`.

Dependencies/integration: uses `amdgpu_ras`, `amdgpu_umc`, generated RSMU/UMC headers, `ras->umc_ecc.ecc[]`, and standard amdgpu RAS function-table wiring.

Integration role: version-specific backend for Sienna Cichlid-era hardware, sitting between older HBM-centric UMC designs and newer swizzle/deferred-error-heavy implementations.

Risks: TODO comments note missing DF C-state protection for the ECC-info path. Conversion logic assumes direct 4KB-block mapping and does not include the more exhaustive candidate-page enumeration seen in later versions. There is duplicated “querry”/“query” logic, including misspelled helper names, which hints at maintenance churn.

Study notes: this file is useful as a transitional model: it already has ECC-info support, but the address conversion is still comparatively simple and direct.
