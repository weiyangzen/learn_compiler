# Research: sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_mbx_fw.h

Source group: `group-002600-cf3392c24524`
Grouped report: `Docs/researches/groups/group-002600-cf3392c24524_research.md`

## `sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_mbx_fw.h`
- Purpose: Defines the firmware command protocol structures and opcodes used by rnpgbe.
- Important symbols/configuration: `enum MUCSE_FW_CMD`, `MUCSE_MBX_REQ_HDR_LEN`, `struct mucse_hw_info`, `struct mbx_fw_cmd_req`, and `struct mbx_fw_cmd_reply`.
- Dependencies: Used by `rnpgbe_mbx_fw.c`.
- Integration role: Wire-format ABI between host driver and Mucse firmware.
- Risks: Packed structures and little-endian fields require exact layout compatibility. The fixed payload unions are small and version evolution would need care.
- Study notes: `reply.mac_addr.addrs[4]` and `reply.hw_info` show the protocol is already multi-port/multi-function aware even though the driver currently uses port 0.
