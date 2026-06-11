# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cgx_fw_if.h

Source group: `group-002532-45e1592fb558`
Grouped report: `Docs/researches/groups/group-002532-45e1592fb558_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cgx_fw_if.h`
- Purpose: firmware-command/event protocol definition for CGX: versioning, command/event IDs, status/error enums, speed/mode enums, bitfield layouts for command and response scratch registers, and helper macro `FIELD_SET`.
- Important symbols/config: `CGX_FIRMWARE_MAJOR_VER/MINOR_VER`, `enum cgx_cmd_id`, `enum cgx_evt_id/type`, `enum cgx_error_type`, `enum cgx_link_speed`, `enum CGX_MODE_`, plus response/command bit masks like `RESP_LINKSTAT_*`, `CMDREG_ID`, `CMDMODECHANGE_*`, `LINKCFG_TIMEOUT`.
- Dependencies/integration/risk: consumed directly by `cgx.c` when encoding firmware requests and decoding interrupt-delivered responses. This file is effectively an ABI contract; version mismatch or bitfield drift would break link control even if code still compiles.
