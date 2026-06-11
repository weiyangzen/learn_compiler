# Research: sources/bpf-next/drivers/net/ethernet/i825xx/ether1.c

Source group: `group-002472-c92a075e2d22`
Grouped report: `Docs/researches/groups/group-002472-c92a075e2d22_research.md`

## `sources/bpf-next/drivers/net/ethernet/i825xx/ether1.c`
- **Purpose:** Acorn Ether1 i82586 driver using the card’s onboard RAM as command/data memory, with page-windowed RAM access and ARM-specific buffer copy assembly.
- **Important symbols/config:** RAM layout constants (`TX_AREA_*`, `RX_AREA_*`), `ether1_writebuffer()/readbuffer()`, RAM self-test, `ether1_init_for_open()`, TX allocator `ether1_txalloc()`, IRQ handler, command/RX descriptor setup in card RAM.
- **Dependencies/integration:** Uses `ether1.h` wire-format structs/macros, Acorn expansion-card APIs, direct MMIO windowing, and `net_device` ops.
- **Risks/study notes:** Card RAM layout is manually packed and fragile. `ether1_setmulticastlist()` is a stub, so multicast filtering support is effectively absent in visible code. TX ring logic depends on chained NOP/TX commands stored in device RAM.
