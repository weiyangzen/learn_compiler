# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_pm4_opcodes.h

Source group: `group-001372-9a2eba4bce53`
Grouped report: `Docs/researches/groups/group-001372-9a2eba4bce53_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_pm4_opcodes.h`
- Purpose: central opcode list for PM4 type-3 packets plus packet-type constants.
- Important symbols/configuration: `enum it_opcode_type` includes scheduler opcodes `IT_SET_RESOURCES`, `IT_MAP_PROCESS`, `IT_MAP_QUEUES`, `IT_UNMAP_QUEUES`, `IT_QUERY_STATUS`, `IT_RUN_LIST`, plus generic compute opcodes; `PM4_TYPE_0/2/3`.
- Dependencies: used by `pm_build_pm4_header` and all packet encoders.
- Integration role: keeps packet builders readable and consistent across VI and v9 backends.
- Risks: these constants are hardware ABI, not ordinary software enums; incorrect values would still compile but emit invalid packets.
- Study notes: the scheduler-specific opcodes are clustered at `0xA0`-`0xA5`, which makes the control-plane command set easy to spot.
