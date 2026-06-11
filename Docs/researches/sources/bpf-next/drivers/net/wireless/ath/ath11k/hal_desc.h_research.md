# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/hal_desc.h

Source group: `group-002733-c62f790a6ee1`
Grouped report: `Docs/researches/groups/group-002733-c62f790a6ee1_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/hal_desc.h`
- **Purpose:** Hardware descriptor ABI catalog for ath11k. It defines the packed on-ring/on-memory layouts for RX, TX, REO, TCL, CE, and WBM descriptors plus the associated bitfields and TLV tags.
- **Important symbols/config:** `ath11k_buffer_addr` is the shared 40-bit DMA address + RBM + SW cookie container used almost everywhere. `enum hal_tlv_tag` is the master TLV namespace used by monitor/status parsing. There are many descriptor-local masks such as `HAL_REO_DEST_RING_INFO*`, `HAL_TCL_DATA_CMD_INFO*`, `HAL_CE_*`, `HAL_WBM_RELEASE_INFO*`, and `HAL_RX_REO_QUEUE_INFO*`.
- **Key data structures:** Packed wire/layout structs include `hal_reo_dest_ring`, `hal_reo_entrance_ring`, `hal_tcl_data_cmd`, CE source/destination/status descriptors, `hal_wbm_release_ring`, `hal_rx_msdu_link`, `hal_rx_reo_queue`, `hal_reo_update_rx_queue`, and the various REO status structs. These are the binary contract consumed by `hal_rx.c` and `hal_tx.c`.
- **Dependencies/integration:** Includes `core.h` for kernel types/macros. This header supplies the field definitions that higher-level HAL code reads and writes with `FIELD_PREP`/`FIELD_GET`. It is the shared schema layer between software queues and device DMA engines.
- **Risks/study notes:** The file is spec-dense and a single mask error changes ABI behavior. A visibly suspicious macro is `HAL_RX_REO_QUEUE_INFO2_MSDU_COUNT (31, 7)`, which lacks `GENMASK(...)` unlike neighboring definitions. Several RX HE bit definitions reuse or overlap bits, which may be intentional spec overloading but are worth validating when debugging parser output. Study this header alongside the producer/consumer comments; those comments explain ownership transitions better than the struct names alone.
