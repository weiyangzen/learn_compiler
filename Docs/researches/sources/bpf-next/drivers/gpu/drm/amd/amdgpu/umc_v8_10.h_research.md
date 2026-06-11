# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v8_10.h

Source group: `group-001361-7c813125bbe8`
Grouped report: `Docs/researches/groups/group-001361-7c813125bbe8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v8_10.h`
Purpose: constants and address-mapping macros for UMC v8.10.

Important symbols/configuration: small per-node topology (`CHANNEL_INSTANCE_NUM=2`, `UMC_INSTANCE_NUM=2`), dynamic `UMC_V8_10_TOTAL_CHANNEL_NUM(adev)`, CE counter init constants, NA column-bit constant `UMC_V8_10_NA_C5_BIT`, and the `SWIZZLE_MODE_*` macros used to rebuild physical addresses.

Dependencies/integration: consumed by `umc_v8_10.c`; exports both standard and `ext0` channel-index tables.

Risks: `UUMC_V8_10_CE_INT_THRESHOLD` appears to have an extra leading `U` in the macro name, though it is used consistently inside the header. The swizzle macros assume callers pass sane values and provide no validation.

Study notes: this header is mostly an address-mapping formula sheet; understanding its macros is necessary to follow UE page retirement in the `.c` file.
