# Research: sources/bpf-next/drivers/memory/renesas-xspi-if-regs.h

Source group: `group-002275-5680cdcfbbcb`
Grouped report: `Docs/researches/groups/group-002275-5680cdcfbbcb_research.md`

## `sources/bpf-next/drivers/memory/renesas-xspi-if-regs.h`
Purpose: register and bitfield definitions for the Renesas RZ xSPI block used by the xSPI path in `renesas-rpc-if.c`.

Important symbols/configuration:
- Register offsets for wrapper, bridge-map, command-map, manual command buffers, calibration, and interrupt registers (`XSPI_WRAPCFG`, `XSPI_CMCFG*`, `XSPI_CDTBUF0`, `XSPI_CDD*BUF0`, `XSPI_INTS/INTC/INTE`).
- Encoders for command/address/data sizes and protocol selection (`XSPI_CDTBUF_*`, `XSPI_LIOCFG_PRTMD`).
- `MWRSIZE_MAX` caps bridge-map writes at 64 bytes.
- `PROTO_1S_2S_2S`, `PROTO_2S_2S_2S`, `PROTO_1S_4S_4S`, `PROTO_4S_4S_4S` are the protocol mode constants computed by `xspi_prepare_impl`.

Dependencies/integration:
- Pure header, consumed by the core driver. No standalone logic.
- Assumes Linux `BIT()`/mask conventions from `<linux/bits.h>`.

Risks:
- Macro naming mixes full-command and upper-byte forms (`RDCMD`, `RDCMD_UPPER_BYTE`, `WRCMD_UPPER`); callers must choose the right packing.
- Width comments and masks are hardware-specific; incorrect reuse on another IP revision would silently misprogram the controller.

Study notes:
- Keep this header beside `xspi_manual_xfer_impl` and `xspi_dirmap_*`; nearly every write there is a direct application of these macros.
- `XSPI_CDTBUF_CMD_FIELD()` only inserts an 8-bit command into the upper byte of a 16-bit command field, matching the driver’s optional opcode concatenation behavior.
