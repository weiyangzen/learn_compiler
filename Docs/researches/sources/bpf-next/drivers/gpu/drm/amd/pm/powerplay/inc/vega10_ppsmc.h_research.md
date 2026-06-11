# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/vega10_ppsmc.h

Source group: `group-001594-04e97ddb1075`
Grouped report: `Docs/researches/groups/group-001594-04e97ddb1075_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/vega10_ppsmc.h`
Purpose: Vega10 SMU message/response protocol definition.

Important symbols/configuration:
- `SMU_UCODE_VERSION 0x001c0800` pins the expected firmware generation.
- `PPSMC_MSG_*` enumerates a smaller, more structured command set than older SMU7 headers: feature masks, table transfers, BACO, min/max clock index controls, telemetry reads, display clock requests, ACG, package power, DIDT, etc.
- `PPSMC_Message_Count` gives an upper bound for message IDs.

Dependencies:
- Standalone protocol header with packed scope only.

Integration role:
- Used by Vega10 SMU manager code to negotiate driver interface version, transfer PP/WM/metrics tables, and control clocks/thermals/features.

Risks:
- Message semantics are tightly coupled to the matching `smu9_driver_if.h` table definitions.
- `typedef int PPSMC_Msg` differs from other generations that use fixed-width unsigned types; code assuming uniform type width can be brittle.

Study notes:
- Compared with Tonga, this generation leans more on structured table transfer and explicit feature enable/disable messages.
- Message set lines up with SMU9 concepts like driver DRAM/table addresses and clock indices.
