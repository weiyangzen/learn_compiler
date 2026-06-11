# Research: sources/bpf-next/drivers/thunderbolt/sb_regs.h

Source group: `group-003370-88344d7786c5`
Grouped report: `Docs/researches/groups/group-003370-88344d7786c5_research.md`

## `sources/bpf-next/drivers/thunderbolt/sb_regs.h`
- Purpose: sideband register/opcode definitions for USB4 routers/retimers, plus bitfields for lane margining commands/results.
- Important symbols:
  - Register IDs such as `USB4_SB_VENDOR_ID`, `USB4_SB_PRODUCT_ID`, `USB4_SB_OPCODE`, `USB4_SB_METADATA`, `USB4_SB_DATA`.
  - `enum usb4_sb_opcode` encodes 32-bit command tags for retimer/router operations: enumerate retimers, set/unset inbound SBTX, NVM set offset/write/auth/read, margining capability/run/read status.
  - `USB4_SB_METADATA_NVM_AUTH_WRITE_MASK` is the metadata mask tied to NVM auth/write operations.
  - Large sets of `USB4_MARGIN_CAP_*`, `USB4_MARGIN_HW_*`, and `USB4_MARGIN_SW_*` macros define protocol-visible field layouts for hardware/software lane margining.
- Dependencies/integration:
  - Consumed by retimer code and other USB4 sideband implementations via `usb4_port_sb_read/write()` and higher-level helpers.
  - ABI-relevant: these values are effectively protocol constants; wrong definitions would break router/retimer communication rather than only internal logic.
- Risks:
  - The opcode values are magic 32-bit ASCII-like tags; any mismatch is silent at compile time and catastrophic at runtime.
  - Margining bitfield macros are dense and overlapping by context; misuse across capability/result packet types would be easy.
- Study notes: this file is pure protocol definition, so the main task is mapping each macro/opcode to its consumer paths in `retimer.c`, USB4 port/router ops, and margining code.
