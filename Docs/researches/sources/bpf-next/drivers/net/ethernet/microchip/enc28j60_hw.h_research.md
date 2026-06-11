# Research: sources/bpf-next/drivers/net/ethernet/microchip/enc28j60_hw.h

Source group: `group-002588-0901da3d2caf`
Grouped report: `Docs/researches/groups/group-002588-0901da3d2caf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/enc28j60_hw.h`
- **Purpose:** Hardware ABI header for ENC28J60: control-register encodings, PHY register numbers, bit masks, SPI opcodes, FIFO layout, status-vector decoding, and fixed buffer boundaries.
- **Important symbols/configuration:** Register encoding uses `ADDR_MASK`, `BANK_MASK`, and `SPRD_MASK` to embed address/bank/type in one constant. It defines all SFR/MAC/PHY registers, control bits like `ECON1_RXEN`, packet filter bits like `ERXFCON_*`, TSV/RSV extraction macros, and memory layout constants `TXSTART_INIT`, `TXEND_INIT`, `RXSTART_INIT`, `RXEND_INIT`.
- **Dependencies:** Consumed directly by `enc28j60.c`; no standalone runtime behavior.
- **Integration role:** This header is the single source of truth for how the driver translates software operations into SPI register/buffer commands and how it interprets status words returned by the chip.
- **Risks and study notes:** Many driver quirks are encoded here as “magic constants”: reversed MAC-address register order, RX/TX buffer partitioning inside 8 KB SRAM, and bit positions for TSV/RSV parsing. Any change to receive/transmit behavior must be checked against these layout constants and the errata-related comments embedded in the implementation.
