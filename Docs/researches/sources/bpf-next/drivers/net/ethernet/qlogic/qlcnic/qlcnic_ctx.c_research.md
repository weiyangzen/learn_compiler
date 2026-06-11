# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_ctx.c

Source group: `group-002626-da71859bf5dc`
Grouped report: `Docs/researches/groups/group-002626-da71859bf5dc_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_ctx.c`
- Purpose: mailbox command marshalling plus RX/TX context creation/destruction and DMA ring resource management for firmware-visible queue state.
- Important symbols/configuration: static mailbox metadata table `qlcnic_mbx_tbl`, `qlcnic_82xx_alloc_mbx_args()`, `qlcnic_82xx_issue_cmd()`, `qlcnic_82xx_fw_cmd_create_rx_ctx()`, `qlcnic_82xx_fw_cmd_create_tx_ctx()`, `qlcnic_alloc_hw_resources()`, `qlcnic_fw_create_ctx()`, `qlcnic_fw_destroy_ctx()`.
- Dependencies: depends on CRB register layout from hardware headers, DMA-coherent allocation, mailbox semaphore helpers (`qlcnic_api_lock`), interrupt-table state in `ahw->intr_tbl`, and many adapter queue/ring structures.
- Integration role: this file is the bridge between software queue objects and firmware contexts. Driver bring-up cannot transmit or receive until these mailbox commands succeed and the returned CRB addresses are stored into ring objects.
- Risks and study notes: `qlcnic_82xx_alloc_mbx_args()` returns `0` even if the requested command is missing from `qlcnic_mbx_tbl`, which can leave `cmd` uninitialized; cleanup paths are complex and easy to mismatch with the interrupt mode used; all mailbox/DMA data structures rely on explicit little-endian conversions and exact layout; queue counts and MSI-X indexing are split across multi-TX and non-multi-TX paths.
