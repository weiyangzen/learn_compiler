# Research: sources/bpf-next/drivers/mmc/host/ushc.c

Source group: `group-002327-d17ca3a8646d`
Grouped report: `Docs/researches/groups/group-002327-d17ca3a8646d_research.md`

## `sources/bpf-next/drivers/mmc/host/ushc.c`
- Purpose: USB-attached SD host controller driver for CSR USHC v2 devices; implements a CBW/data/CSW protocol over URBs and only targets SDIO-capable version-2 hardware.
- Important symbols/config: vendor control requests `USHC_*`, packed protocol structs `ushc_cbw`/`ushc_csw`, `struct ushc_data`, request path `ushc_request()`, interrupt URB callback `int_callback()`, and power/clock/host-control helpers using USB control messages.
- Dependencies/integration: bound as a USB driver, not platform/MMIO; integrates with MMC core through `request`, `set_ios`, `get_cd`, and SDIO interrupt enable, while using bulk URBs for command/data/response and an interrupt URB for card/SDIO status.
- Risks/study notes: explicitly rejects `MMC_RSP_136` and limits the host to `max_segs = 1`, so only one SG element is supported; command-with-data requests are rejected below 6 MHz due to device FIFO limitations; `cbw->cmd_idx` is an 8-bit field but is assigned with `cpu_to_le16(req->cmd->opcode)`, which is suspicious/truncation-prone even if opcodes fit today.
