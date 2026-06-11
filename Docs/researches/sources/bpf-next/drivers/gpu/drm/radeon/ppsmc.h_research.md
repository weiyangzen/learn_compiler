# Research: sources/bpf-next/drivers/gpu/drm/radeon/ppsmc.h

Source group: `group-001781-c36c86c4f679`
Grouped report: `Docs/researches/groups/group-001781-c36c86c4f679_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/ppsmc.h`
- Purpose: common SMC control/message header for Radeon power-management firmware interaction.
- Important symbols/configuration: software-state flags `PPSMC_SWSTATE_FLAG_*`; thermal/system/extra-state flags such as `PPSMC_SYSTEMFLAG_*` and `PPSMC_EXTRAFLAGS_*`; fan-control enum `FAN_CONTROL`; firmware result codes `PPSMC_Result_OK` and `PPSMC_Result_Failed`; many `PPSMC_MSG_*` command IDs covering state switching, CAC, ULV, DPM, PCIe, fan, thermal, and media blocks.
- Dependencies: packed with `#pragma pack(push, 1)` and uses fixed-width integer typedefs. Intended to be included by power-management code that sends message IDs to the SMC.
- Integration role: defines the driver-to-SMC message vocabulary across multiple ASIC generations. It complements `nislands_smc.h`, which defines data payload layout.
- Risks: the message namespace mixes 8-bit, 16-bit, and some macros declared as `uint32_t` even though `PPSMC_Msg` is `uint16_t`; values shown here still fit, but width handling must stay consistent. `PPSMC_MSG_PCIeDPM_Disable` is defined twice.
- Study notes: separate the legacy 8-bit messages from the later CI/KV/KB and TN-era IDs; they represent different firmware command sets sharing one header.
