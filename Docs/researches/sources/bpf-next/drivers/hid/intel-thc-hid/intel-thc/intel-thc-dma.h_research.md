# Research: sources/bpf-next/drivers/hid/intel-thc-hid/intel-thc/intel-thc-dma.h

Source group: `group-001871-3afe39770e8a`
Grouped report: `Docs/researches/groups/group-001871-3afe39770e8a_research.md`

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-thc/intel-thc-dma.h`
Purpose: DMA data-model header for Intel THC. It defines DMA channels, PRD entry/table layout, per-channel configuration, global DMA context, constants, and exported DMA APIs.

Important symbols/configuration: `enum thc_dma_channel`, `struct thc_prd_entry`, `struct thc_prd_table`, `struct thc_dma_configuration`, `struct thc_dma_context`, `PRD_ENTRIES_NUM`, `PRD_TABLES_NUM`, pointer wrap constants, and default pause-poll timing.

Dependencies: core DMA/kernel types and forward declaration of `struct thc_device`.

Integration role: describes the ABI between the generic THC device layer and DMA implementation. It also captures hardware assumptions: 1KB-aligned addresses, 54-bit destination addresses, 4KB SG granularity, 16 PRD entries/table, 16 tables for RX channels.

Risks: the PRD bitfield layout depends on compiler/kernel bitfield rules for `u64`; in-kernel code accepts that, but it is still an ABI-sensitive representation. The comments note hardware can support more PRD entries/tables than the driver allocates, so throughput/latency tuning is capped by driver policy, not hardware maximum.

Study notes: `is_enabled` is inferred from nonzero max-packet-size configuration, not from an explicit enable API. `rx_max_size_en` and `rx_int_delay_en` in `thc_dma_context` are temporary SWDMA bookkeeping flags, not steady-state feature ownership.
