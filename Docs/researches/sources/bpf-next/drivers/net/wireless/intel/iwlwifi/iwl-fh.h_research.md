# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-fh.h

Source group: `group-002809-527c3810df1b`
Grouped report: `Docs/researches/groups/group-002809-527c3810df1b_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-fh.h`
- Purpose: central register/descriptor map for the Flow Handler (FH/TFH/RFH) DMA engines, RX/TX queue memory layout, and packed on-wire/on-DMA structs (`iwl_tfd`, `iwl_tfh_tfd`, `iwl_rb_status`, byte-count entries).
- Important symbols: queue/register range constants (`FH_MEM_*`, `RFH_*`, `TFH_*`, `SCD`-adjacent TX/RX registers), queue helpers like `FH_MEM_CBBC_QUEUE()`, DMA helpers like `iwl_get_dma_hi_addr()`, queue sizing macros, and packed TB/TFD structs that define ABI with device DMA.
- Dependencies: uses `iwl_trans`/`mac_cfg` to branch on generation (`gen2`, `mq_rx_supported` elsewhere), Linux bit helpers, DMA address helpers, and RX queue constants such as `IWL_MAX_RX_HW_QUEUES`.
- Integration role: included by transport/IO code for register dumps, DMA setup, queue programming, buffer sizing, and layout correctness across pre-22000, 22000+, AX210/BZ/IMR variants.
- Risks/study notes: this header is hardware contract, so alignment/bitfield comments matter more than naming; many addresses are generation-specific and the inline queue selector warns only at runtime; duplicate-looking RX size macros encode subtly different device families and should be traced together with caller generation checks.
