# Research: sources/bpf-next/drivers/net/ethernet/ibm/emac/mal.c

Source group: `group-002474-ff409c500fcb`
Grouped report: `Docs/researches/groups/group-002474-ff409c500fcb_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/mal.c`
Purpose: implements the Memory Access Layer transport shared by one or more EMACs. MAL owns descriptor rings, DCR programming, IRQ handling, and NAPI polling that multiplexes attached commac clients.

- Important symbols: `mal_register_commac`, `mal_unregister_commac`, `mal_set_rcbs`, `mal_enable/disable_{tx,rx}_channel`, `mal_poll_add/del`, `mal_poll`, `mal_probe/remove`, plus IRQ handlers `mal_txeob`, `mal_rxeob`, `mal_txde`, `mal_rxde`, `mal_serr`, `mal_int`.
- Configuration: version and features come from OF compatibility (`ibm,mcmal`, `ibm,mcmal2`, `ibm,mcmal-405ez`) and Kconfig flags for `MAL_FTR_CLEAR_ICINTSTAT` / `MAL_FTR_COMMON_ERR_INT`. BD ring size is derived from `NUM_TX_BUFF`, `NUM_RX_BUFF`, and MAL channel counts.
- Dependencies: depends on `core.h` for debug and register-dump headers, `mal.h` for DCR/register definitions and `struct mal_instance`, and Linux OF/platform/IRQ/NAPI/DMA APIs.
- Integration role: EMAC instances register a `struct mal_commac` with per-device callbacks. MAL NAPI first frees TX completions for all commacs, then budget-dispatches RX polling. This is the shared DMA/event engine underneath EMAC datapath.
- Risks: DCR programming is architecture-specific; the RX enable/disable channel bit remapping for channels divisible by 8 is easy to miss. IRQ/NAPI sequencing is subtle: EOB IRQs are disabled during polling, RXDE can mark channels stopped, and the “rotting packet” retry path can reschedule poll after completion.
- Study notes: understand MAL as a shared scheduler. `mal_poll()` is the key routine: it explains why EMAC RX/TX routines are callback-style rather than direct IRQ handlers.
