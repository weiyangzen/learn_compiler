# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/pcie/ctxt-info.c

Source group: `group-002821-83e4fb492f33`
Grouped report: `Docs/researches/groups/group-002821-83e4fb492f33_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/pcie/ctxt-info.c`

- Purpose: shared legacy context-info support and DMA helpers used by the PCIe transport, including allocation of firmware sections/paging and initialization of the older `iwl_context_info` boot structure.
- Important symbols: `iwl_pcie_ctxt_info_dma_alloc_coherent()` retries allocations that cross a 4 GB boundary; `iwl_pcie_ctxt_info_alloc_dma()` copies arbitrary payloads into coherent DMA; `iwl_pcie_init_fw_sec()` splits firmware image sections into LMAC/UMAC/paging chunks using separator offsets; `iwl_pcie_ctxt_info_init()` fills the legacy context-info structure and kicks firmware self-load; `iwl_pcie_ctxt_info_free_paging()` and `iwl_pcie_ctxt_info_free()` release long-lived allocations.
- Configuration and dependencies: depends on firmware image section layout conventions, RX/TX queue DMA addresses, queue-size macros, and transport register helpers from `internal.h`.
- Integration role: provides the common DMA-allocation primitives used by both legacy and v2 context-info code, while also directly supporting older devices that boot via the legacy context-info block.
- Risks: the 4 GB-boundary avoidance is recursive and capped at depth 2, so pathological DMA fragmentation can still fail. `iwl_pcie_init_fw_sec()` performs staged allocations across multiple arrays; partial-failure cleanup relies on higher-level teardown being correct. Separator-based firmware section parsing is fragile if image layout contracts change.
- Study notes: this file is the best place to understand how firmware images are physically laid out in host DRAM before the device self-loads them.
