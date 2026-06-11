# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v6_7.c

Source group: `group-001361-7c813125bbe8`
Grouped report: `Docs/researches/groups/group-001361-7c813125bbe8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v6_7.c`
Purpose: UMC v6.7 RAS backend with both live-register and cached ECC-info query paths, plus hashed channel address conversion.

Important symbols/configuration: `umc_v6_7_channel_idx_tbl_first/second` provide topology tables. `get_umc_v6_7_reg_offset()` remaps linear channel numbering into a non-linear register layout. `umc_v6_7_convert_error_address()` expands one normalized address into multiple retired physical pages by iterating `[C4:C2]` and toggling `R14`. `umc_v6_7_query_ras_poison_mode()` infers poison/fatal behavior from `UMCCH0_0_EccCtrl`.

Dependencies/integration: depends on `amdgpu_ras`, `amdgpu_umc`, generated UMC headers, `adev->df.hash_status` via header macros, and the generic `amdgpu_umc_loop_channels` iterator. It also consumes `ras->umc_ecc.ecc[]` for the ECC-info path.

Integration role: bridges hardware status into generic CE/UE counting and retired page generation for an architecture with channel-hash effects.

Risks: address conversion is subtle because it relies on hashed CH4 behavior and multiple possible column/row combinations. The file duplicates logic across “ecc_info” and live-register paths, which raises maintenance risk. Debug `dev_info` logging is verbose when errors occur.

Study notes: understand the header’s `SET_CHANNEL_HASH()` macro before reading the conversion function. The distinction between the ECC-info path and the direct register path is important: one consumes cached firmware/interrupt state, the other polls hardware.
