# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4vf/adapter.h

Source group: `group-002438-87dee1e001f4`
Grouped report: `Docs/researches/groups/group-002438-87dee1e001f4_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4vf/adapter.h`

Purpose: private core header for the VF driver, defining adapter/port/queue state and the OS-facing hooks the common VF code expects.

Important symbols/configuration:
- Queue and interrupt sizing constants: `MAX_NPORTS`, `MAX_PORT_QSETS`, `MSIX_*`, `MAX_INGQ`, `MAX_EGRQ`.
- Core state structs:
  - `struct port_info`: per-VI/per-port state.
  - `struct sge_fl`, `struct sge_rspq`, `struct sge_eth_rxq`, `struct sge_txq`, `struct sge_eth_txq`, `struct sge`: queue engine model.
  - `struct adapter`: top-level VF device state, PCI mappings, port array, locks, mailbox log, MAC hash list.
- Reverse-map helpers: `EQ_IDX`, `IQ_IDX`, `EQ_MAP`, `IQ_MAP`.
- Inline register I/O wrappers: `t4_read_reg`, `t4_write_reg`, `t4_read_reg64`, `t4_write_reg64`, plus fallback `readq`/`writeq`.
- Conversion helpers: `netdev2pinfo`, `adap2pinfo`, `netdev2adap`.

Dependencies:
- Linux networking, PCI, DMA, interrupt, spinlock, skb headers.
- Pulls in PF/common hardware definitions from `../cxgb4/t4_hw.h`.

Integration role:
- Shared internal ABI between `cxgb4vf_main.c`, queue code, and VF common code.
- Encodes how firmware queue IDs map to software queue objects and how one VF exposes a single Linux netdev/port model.

Risks:
- `MAX_NPORTS = 1` is a hard product assumption in this subset; code elsewhere still iterates generically.
- Queue reverse maps assume compact queue ID ranges derived from `base + cntxt_id`.
- Fallback `readq`/`writeq` composes 64-bit MMIO from two 32-bit accesses; that is portable but can matter for ordering/atomicity expectations.
- Many fields are initialized later; misuse before queue bring-up would be easy.

Study notes:
- The most important mental model is `adapter -> sge -> rxq/txq`, with firmware absolute queue IDs translated back through `egr_base`/`ingr_base`.
- `rspq_handler_t` is the main dispatch hook for response queue consumers.
