# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/cz_ppsmc.h

Source group: `group-001591-1b184c170978`
Grouped report: `Docs/researches/groups/group-001591-1b184c170978_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/cz_ppsmc.h`
Purpose: older Carrizo-era SMC message/result definitions and related fan/DPM enums.

Important symbols/configuration:
- Defines `PPSMC_Result_*`, `PPSMC_MSG_*`, `FDO_MODE_*`, `enum FAN_CONTROL`, `enum DPM_ARRAY`, and feature masks like `SCLK_DPM_MASK`.
- Message IDs cover driver/SMC control, DPM bounds, clock table transfers, logging, and watermark programming.

Dependencies:
- Standalone packed ABI header.

Integration role:
- Not directly referenced by the Vega20 files shown, but documents legacy PowerPlay/SMC messaging vocabulary shared across the codebase family.

Risks:
- Message ID namespaces are ASIC-generation specific; using the wrong header for a target SMU would be catastrophic.
- Similar names exist across generations with different numeric values/semantics.

Study notes:
- Relevant mainly as historical context: Vega20 uses different SMU11 messaging headers, but this file shows the long-lived PowerPlay pattern of numeric SMC RPC IDs.
