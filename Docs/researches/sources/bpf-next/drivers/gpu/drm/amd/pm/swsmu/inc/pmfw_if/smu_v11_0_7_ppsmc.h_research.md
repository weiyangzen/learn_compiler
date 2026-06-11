# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_0_7_ppsmc.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_0_7_ppsmc.h`
- Purpose: SMU v11.0.7 PPSMC message-number map and response codes.
- Important symbols/config: response codes `PPSMC_Result_*`; command IDs covering feature masks, table transfer, BACO/D3, DPM min/max frequency control, power gating, AC/DC notifications, BTC, platform settings, and reset paths. `PPSMC_Message_Count` is `0x5E`.
- Dependencies: pairs with separate driver-interface/table headers; alone it only defines numeric protocol constants.
- Integration role: driver sends these message IDs through the SMU mailbox; table IDs/structs from other headers are payloads referenced by `TransferTable*` and related commands.
- Risks: numeric values are firmware ABI. Some numbering gaps and late-added commands (`0x56`, `0x57`, `0x5D`) imply historic expansion; a wrong message table for the ASIC would silently misroute commands.
- Study notes: group commands by function rather than raw order: setup/table transfer, BACO/D3, DPM, power gating, reset, AC/DC/BTC, misc platform knobs.
