# Research: sources/bpf-next/drivers/net/ethernet/tehuti/tehuti.h

Source group: `group-002664-3750faa6247f`
Grouped report: `Docs/researches/groups/group-002664-3750faa6247f_research.md`

## `sources/bpf-next/drivers/net/ethernet/tehuti/tehuti.h`
- Purpose: private ABI for the legacy `tehuti.c` driver, including compile-time feature switches, register map, descriptor layouts, FIFO/DB structures, and debug/assertion macros.
- Important symbols: build switches `BDX_TSO`, `BDX_LLTX`, `BDX_DELAY_WPTR`, optional `BDX_MSI`; core structs `bdx_priv`, `fifo`, `rxdb`, `txdb`, `rxf_desc`, `rxd_desc`, `txd_desc`; register helpers `READ_REG`/`WRITE_REG`; interrupt masks like `IR_RUN`; coalescing helpers `INT_REG_VAL`.
- Dependencies/integration: included by the legacy driver only in the visible subset; wraps endian conversion, DMA address slicing, VLAN/IP/TCP headers, and PCI register offsets into a single header.
- Risks: many macros embed assumptions about local variable names or calling context (`BDX_MAX_TX_LEVEL` depends on `priv` in scope); register offsets extend up to `0x7000` while `BDX_REGS_SIZE` is only `0x1000`, so that constant is not a full hardware address-space model; `BDX_ASSERT` is `BUG_ON`, so mistakes are fatal in-kernel.
- Study notes: this file is the hardware glossary for `tehuti.c`; reading the descriptor field extractors and IRQ masks first makes the main datapath much easier to decode.
