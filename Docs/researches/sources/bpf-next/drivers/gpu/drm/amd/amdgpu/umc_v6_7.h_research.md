# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v6_7.h

Source group: `group-001361-7c813125bbe8`
Grouped report: `Docs/researches/groups/group-001361-7c813125bbe8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v6_7.h`
Purpose: UMC v6.7 constants, channel-hash macros, and exports.

Important symbols/configuration: CE counter init constants, `UMC_V6_7_INST_DIST`, topology sizes, bad-page fanout constants, PA bit positions (`PA_CH4_BIT`, `PA_C2_BIT`, `PA_R14_BIT`), and the `CHANNEL_HASH`/`SET_CHANNEL_HASH` macros that fold DF hash-status bits into PA channel reconstruction.

Dependencies/integration: exposed to `umc_v6_7.c` and any caller needing address-conversion helpers or channel tables.

Risks: the hash macros directly reference `adev->df.hash_status`; callers must use them in scopes where `adev` exists. Macro evaluation side effects would be dangerous if nontrivial expressions were passed.

Study notes: this header contains the key architectural difference for v6.7: PA channel bits are reconstructed, not copied directly.
