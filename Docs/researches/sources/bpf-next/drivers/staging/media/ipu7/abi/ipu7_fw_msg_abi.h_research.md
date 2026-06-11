# Research: sources/bpf-next/drivers/staging/media/ipu7/abi/ipu7_fw_msg_abi.h

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/abi/ipu7_fw_msg_abi.h`
- Purpose: generic device/graph/task messaging ABI, likely for PSYS/runtime graph control.
- Important symbols: `enum ipu7_msg_type`, node/link/profile/term structs, device/graph/task open/close/request/ack messages, task/graph/device error enums, queue ID limits and compile-time `#error` checks.
- Dependencies: `ipu7_fw_common_abi.h`.
- Integration role: provides the higher-level graph/task control protocol layered on the common TLV/message ABI.
- Risks: large packed-TLV surface with many nested lists and option blocks; mis-sized queue constants are guarded at compile time, but wire-format correctness remains fragile.
- Study notes: even if unused in the visible runtime subset, this header documents the intended firmware programming model: open device, open graph, send task requests, receive done/events.
