# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3_debugfs.c

Source group: `group-002464-8e01288a4315`
Grouped report: `Docs/researches/groups/group-002464-8e01288a4315_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3_debugfs.c`
- Purpose: builds the HNS3 debugfs tree and implements local seqfile views for queue/ring/register/BD/coalescing/device/page-pool diagnostics, while delegating many hardware-specific views back through `ae_ops->dbg_get_read_func`.
- Important symbols: global metadata arrays `hns3_dbg_dentry[]`, `hns3_dbg_cmd[]`, and `hns3_dbg_cap[]`; local show helpers like `hns3_dbg_tx_queue_info()`, `hns3_dbg_rx_queue_info()`, `hns3_dbg_dev_info()`, `hns3_dbg_page_pool_info()`, and BD dump helpers; lifecycle functions `hns3_dbg_init()`, `hns3_dbg_uninit()`, `hns3_dbg_register_debugfs()`, `hns3_dbg_unregister_debugfs()`.
- Dependencies/integration: uses `hnae3.h` debug command enums and capability bits, `hns3_enet.h` NIC-private types/state bits, and direct MMIO reads from ring/vector register blocks; integrates with the AE ops layer through `dbg_get_read_func` for commands not implemented locally.
- Behavior notes: `hns3_dbg_init()` conditionally skips TM-node output on old hardware and PTP output when PTP capability is absent; queue/BD/page-pool readers repeatedly check `HNS3_NIC_STATE_INITED` and `HNS3_NIC_STATE_RESETTING` to avoid walking freed or resetting state; per-queue BD files are created up to `hns3_get_max_available_channels(handle)`.
- Risks/study notes: `hns3_dbg_dentry[]` is a static global whose `.dentry` fields are rewritten per device, so multi-device lifetime/isolation deserves scrutiny; many readers assume rings or page pools are initialized and return `-EFAULT` otherwise; BD dumping walks every descriptor in a queue, so debugfs reads can be large; some local views expose raw MMIO register values and depend on exact ring layout/state.
