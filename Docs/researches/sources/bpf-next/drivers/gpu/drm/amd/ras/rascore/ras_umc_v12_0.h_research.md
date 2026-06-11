# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_umc_v12_0.h

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_umc_v12_0.h`
- Purpose: AMD RAS UMC v12.0 address-decoding/header contract for HBM bad-page handling and ACA/MCA error-address interpretation.
- Important symbols/configuration: register field masks/shifts for `MCA_UMC_UMC0_MCUMC_ADDRT0` and `MCMP1_IPIDT0`; topology constants like `UMC_V12_0_CHANNEL_INSTANCE_NUM`, `UMC_V12_0_TOTAL_CHANNEL_NUM`, `SOCKET_LFB_SIZE`; extensive PA/row/bank/channel bit maps and conversion macros such as `UMC_V12_0_SOC_PA_TO_*`, `*_TO_PA`, `ACA_IPID_*`, `ACA_ADDR_2_ERR_ADDR`.
- Dependencies/integration: includes `ras.h`; exports `ras_umc_func_v12_0` plus bad-page query APIs, so this is a chip-specific helper layer used by the AMD RAS core implementation elsewhere.
- Risks/study notes: this file is entirely macro-driven and hardware-layout-sensitive; a wrong bit definition silently corrupts address translation, hashing, retirement loops, or ACA routing. Study the bank/channel hash macros and the bad-page retirement constants first, because they encode non-obvious hardware policy.
