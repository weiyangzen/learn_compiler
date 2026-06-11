# Research: sources/bpf-next/drivers/net/ethernet/moxa/moxart_ether.h

Source group: `group-002598-6d4dbd93ebce`
Grouped report: `Docs/researches/groups/group-002598-6d4dbd93ebce_research.md`

## `sources/bpf-next/drivers/net/ethernet/moxa/moxart_ether.h`
- Purpose: register map, descriptor format constants, ring sizing, and private driver state for the MOXA ART MAC.
- Important symbols/configuration: TX/RX descriptor offsets and bitfields (`TX_DESC*`, `RX_DESC*`), ring geometry (`TX_DESC_NUM`, `RX_DESC_NUM`), MMIO register offsets/bit definitions, and `struct moxart_mac_priv_t` holding coherent ring bases, buffer pointers, DMA mappings, indices, SKB tracking, and locks.
- Dependencies: consumed directly by `moxart_ether.c`; uses kernel types like `dma_addr_t`, `spinlock_t`, and `struct sk_buff`.
- Integration role: this header is the hardware contract for the driver. It also contains compile-time guards ensuring `TX_BUF_SIZE`/`RX_BUF_SIZE` fit descriptor size masks.
- Risks: many driver behaviors are encoded by magic register bits here; misunderstanding `*_OWN`, end-of-ring flags, or buffer size masks would break DMA ownership. `tx_buf[RX_DESC_NUM]` in the private struct appears dimensioned with the RX ring constant rather than `TX_DESC_NUM`; because both are 64 here it works, but it is a maintenance hazard.
- Study notes: treat this as the hardware glossary. It is the fastest way to decode what `moxart_ether.c` writes and polls.
