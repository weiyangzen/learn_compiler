# Research: sources/bpf-next/drivers/gpu/drm/amd/include/umsch_mm_4_0_api_def.h

Source group: `group-001577-457f86c7b7a1`
Grouped report: `Docs/researches/groups/group-001577-457f86c7b7a1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/umsch_mm_4_0_api_def.h`
- Purpose: defines the command/logging ABI between the driver and the multimedia micro-scheduler (`UMSCH`) for MM engines such as `VCN` and `VPE`.
- Important symbols/configuration:
  - ABI framing: `UMSCH_API_VERSION`, `API_FRAME_SIZE_IN_DWORDS = 64`, `API_NUMBER_OF_COMMAND_MAX = 32`, `#pragma pack(push, 4)`.
  - Command classification: `UMSCH_API_TYPE`, `UMSCH_API_OPCODE`.
  - Logging ABI: `UMSCH_LOG_ENTRY_HEADER`, `UMSCH_LOG_ENTRY_DATA`, operation/state enums, `UMSCH_LOG_BUFFER`.
  - Scheduling knobs: `UMSCH_AMD_PRIORITY_LEVEL`, `UMSCH_ENGINE_TYPE`, `UMSCH_AFFINITY`, `VM_HUB_TYPE`, VMID constants.
  - Fixed-size command payload unions: `UMSCHAPI__SET_HW_RESOURCES`, `...SET_SCHEDULING_CONFIG`, `...ADD_QUEUE`, `...REMOVE_QUEUE`, `...SUSPEND`, `...RESUME`, `...RESET`, `...SET_LOGGING_BUFFER`, `...UPDATE_AFFINITY`, `...CHANGE_CONTEXT_PRIORITY_LEVEL`, `...QUERY_UMSCH_STATUS`.
  - Completion protocol: `UMSCH_API_STATUS` embeds completion fence address/value into commands.
- Dependencies:
  - Assumes fixed-width integer types, `bool`, and `static_assert` availability from surrounding kernel headers.
  - Relies on compiler handling of packed structs and bitfields matching the intended wire layout.
- Integration role:
  - This is a binary contract header, not normal in-memory-only C modeling.
  - Driver code likely fills one 64-dword frame per command and submits it on a ring for firmware/scheduler consumption.
  - The `max_dwords_in_api[]` union member makes each command serializable as a raw fixed-length dword array.
- Risks:
  - ABI fragility: packing, bitfield ordering, and `bool` size all matter.
  - Only `UMSCHAPI__SET_HW_RESOURCES` has a size `static_assert`; other unions rely on manual discipline.
  - `entries[1]` in `UMSCH_LOG_BUFFER` is the old trailing-array idiom and requires careful allocation math.
  - Several fields are reserved or comment-defined rather than type-safe, so producer/consumer drift is possible.
- Study notes:
  - Read the file as a protocol spec: header `type/opcode/dwsize` identifies the frame, then engine/context/fence fields drive execution.
  - `ADD_QUEUE` and `SET_HW_RESOURCES` are the central setup commands; the rest are lifecycle or diagnostics controls.
  - Affinity and engine masks show this scheduler is explicitly multi-engine, not a generic queue manager.
