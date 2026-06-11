# Research: sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_lib.c

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_lib.c`
- Purpose: common software resource allocator for NITROX queues and crypto context DMA pools.
- Important symbols/config: `nitrox_cmdq_init/cleanup`, `nitrox_alloc_{pktin,aqm}_queues`, `create/destroy_crypto_dma_pool`, `crypto_alloc_context`, `crypto_free_context`, and `nitrox_common_sw_{init,cleanup}`.
- Dependencies/integration/risk: depends on queue types from `nitrox_dev.h`, request types from `nitrox_req.h`, and CSR address macros for queue register binding. Visible risk: `nitrox_common_sw_init()` continues into AQM allocation even if packet-input allocation failed, so its error flow is not strictly staged.
