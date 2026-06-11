# Research: sources/bpf-next/drivers/net/ethernet/ibm/emac/emac.h

Source group: `group-002474-ff409c500fcb`
Grouped report: `Docs/researches/groups/group-002474-ff409c500fcb_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/emac.h`
Purpose: EMAC register map and bit definitions for all supported core variants.

- Important symbols: `struct emac_regs` models common registers plus variant-specific unions for EMAC4 and EMAC4SYNC. Macros define MR0/MR1/TMR/RMR/ISR/STACR/TRTR fields and descriptor status/control bits such as `EMAC_TX_CTRL_*`, `EMAC_TX_ST_*`, `EMAC_RX_ST_*`.
- Configuration/HW semantics: bitfields encode speed/duplex, FIFO sizing, pause flow control, multicast filtering, MDIO transactions, and interrupt causes. Macros like `EMAC4_MR1_OBCI(freq)` and `EMAC_STACR_OPBC(freq)` derive register values from bus frequency.
- Dependencies: used by core, PHY, bridge, and TAH code for raw register programming and error decoding.
- Integration role: this is the ABI contract with the EMAC hardware. `core.c` computes register images almost entirely through these macros.
- Risks: variant unions require correct feature detection; wrong selection would write the wrong register block. Some macros encode “zero means enabled” style fields (`EMAC_MR1_JPSM`, `EMAC_MR1_MWSW_001`) that are easy to misread.
- Study notes: read `struct emac_regs` together with `emac_configure()` in `core.c`; that pairing explains which registers are touched at open/reset time and why.
