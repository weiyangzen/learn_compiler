# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dprtc-cmd.h

Source group: `group-002452-2ba28b968c42`
Grouped report: `Docs/researches/groups/group-002452-2ba28b968c42_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dprtc-cmd.h`
- Purpose: management-complex (MC) command ABI for DPRTC, defining command IDs, version encoding, and packed request/response payload layouts.
- Important symbols: `DPRTC_CMD_BASE_VERSION`, `DPRTC_CMD_VERSION_2`, `DPRTC_CMD()/DPRTC_CMD_V2()`, IRQ command IDs, and packed structs like `dprtc_cmd_open`, `dprtc_cmd_set_irq_mask`, `dprtc_rsp_get_irq_status`.
- Dependencies: Linux endian types (`__le32`) and a caller that copies these structs into `fsl_mc_command.params`.
- Integration role: low-level wire format consumed by `dprtc.c`; the API header `dprtc.h` exposes the semantic operations while this file fixes the binary layout.
- Risks: packed MC ABI means field order, size, and endianness are critical; `SET_IRQ_MASK` alone uses command version 2, so mismatched firmware/API versions are a compatibility hotspot.
- Study notes: map each command struct here to its producer/consumer in `dprtc.c`; verify where request structs are reused as response buffers.
