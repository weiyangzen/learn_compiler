# Research: sources/bpf-next/drivers/media/platform/chips-media/coda/coda_regs.h

Source group: `group-002184-25787b159447`
Grouped report: `Docs/researches/groups/group-002184-25787b159447_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/coda/coda_regs.h`
- Purpose: MMIO register/bitfield map for Chips&Media CODA blocks across multiple IP variants (`CODADX6`, `CODA7`, `CODA9`), including core BIT command mailboxes, GDI DMA/tiled-buffer logic, and CODA9 JPEG registers.
- Important symbols: `CODA_REG_BIT_*` core control/status regs, `CODA_CMD_*` per-command mailbox offsets, `CODA_RET_*` firmware return regs, codec mode constants like `CODA9_MODE_DECODE_H264`, and product-specific reset/AXI/JPEG/GDI bits.
- Dependencies/config: pure macro header; expects Linux bit macros such as `BIT()`. Semantics depend on the active command and hardware generation rather than types.
- Integration role: this is the firmware/driver ABI surface for the CODA driver; higher layers program these offsets directly when issuing decode/encode/FB setup/header/version commands.
- Risks: many offsets are intentionally reused with different meanings by command phase, and many macros are variant-specific aliases on the same offset. Misapplying a `CODA7` field on `CODA9`, or using return offsets outside the matching command flow, would silently program the wrong ABI.
- Study notes: read it in blocks: core registers, sequence init, picture run, encoder setup, framebuffer setup, firmware version, then CODA9 GDI/JPEG sub-blocks.
