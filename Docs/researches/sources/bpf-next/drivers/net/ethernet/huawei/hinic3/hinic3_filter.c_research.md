# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_filter.c

Source group: `group-002471-765f9ab20320`
Grouped report: `Docs/researches/groups/group-002471-765f9ab20320_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_filter.c`
Maintains software MAC filter lists, syncs them to hardware, and derives forced promisc/allmulti fallback when programming fails. Important symbols are `struct hinic3_mac_filter` state transitions, `hinic3_mac_filter_sync`, `hinic3_set_rx_mode_work`, and `hinic3_sync_rx_mode_to_hw`; dependencies are NIC MAC/rx-mode mailbox helpers, netdev address lists, and device feature checks. It integrates with ndo `set_rx_mode` and NIC workqueue processing. Risks include list/state complexity during partial failure rollback, mixed locking around address lists vs filter lists, and forced-promisc behavior masking hardware programming issues; study note: follow the state machine across `WAIT_HW_SYNC/HW_SYNCING/HW_SYNCED/...` carefully.
