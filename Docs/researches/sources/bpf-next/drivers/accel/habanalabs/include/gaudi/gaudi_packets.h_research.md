# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi_packets.h

Source group: `group-001000-052dec8fc41a`
Grouped report: `Docs/researches/groups/group-001000-052dec8fc41a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi_packets.h`
- Purpose: defines the command packet ABI submitted to Gaudi queue managers / command processors.
- Important symbols/config: packet ID extraction (`PACKET_HEADER_PACKET_ID_*`), `enum packet_id`, common control-field masks (`GAUDI_PKT_CTL_*`), and C layouts for each packet type: `packet_nop`, `packet_stop`, `packet_wreg32`, `packet_wreg_bulk`, `packet_msg_long`, `packet_msg_short`, `packet_msg_prot`, `packet_fence`, `packet_lin_dma`, `packet_arb_point`, `packet_repeat`, `packet_wait`, `packet_load_and_exe`, `packet_cp_dma`; multiple field masks for short message, fence, linear DMA, and load-and-execute variants.
- Dependencies: includes `<linux/types.h>` for little-endian integer types.
- Integration role: core binary interface between software command builders and hardware packet decoders; packet validation and queue submission code depend on these exact layouts.
- Risks: all structs are wire-format sensitive; flexible-array packets (`wreg_bulk`) require careful sizing/alignment; comments explicitly say the kernel validates headers before submission, so malformed `header` fields are a primary failure mode.
- Study notes: the ABI is compact and mostly header-plus-payload; `PACKET_MSG_SHORT` versus `PACKET_MSG_LONG/PROT` reflects different address/control paths, while `CP_DMA` and `LIN_DMA` expose two transfer mechanisms.
