# Research: sources/bpf-next/drivers/net/ethernet/brocade/bna/bna.h

Source group: `group-002420-2873071dbebe`
Grouped report: `Docs/researches/groups/group-002420-2873071dbebe_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bna.h`
- Purpose: top-level driver header for the BNA subsystem. It exposes helpers, callbacks, and cross-module function prototypes used by the ENET/IOC path.
- Important symbols: DMA conversion helpers `BNA_SET_DMA_ADDR` / `BNA_GET_DMA_ADDR`, ring index/count macros, RX-mode bitmask helpers, callback-clearing macros, RID-to-object lookup macros, and `bna_mac_find()`. It also declares the public APIs for TX, RX, ENET, IOCETH, and BNAD callbacks.
- Dependencies/integration: bridges `bfa_ioc.h`, `bfi_enet.h`, and driver-local types from `bna_types.h`. `bna_enet.c` uses many of these macros and prototypes.
- Risks/study notes: macro-heavy API with side effects and implicit assumptions about pointer validity, queue depth, and single-threaded event handling. Good study path is to map each prototype here to its FSM owner in implementation files.
