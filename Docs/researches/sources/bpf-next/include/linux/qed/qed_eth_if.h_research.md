# Research: sources/bpf-next/include/linux/qed/qed_eth_if.h

Source group: `group-003804-a078b0bd23d5`
Grouped report: `Docs/researches/groups/group-003804-a078b0bd23d5_research.md`

## `sources/bpf-next/include/linux/qed/qed_eth_if.h`
Public-ish driver interface for Ethernet clients: queue/vport/filter/tunnel/PTP/DCB control structs plus the `qed_eth_ops` vtable exported by the core driver. Important symbols are queue start parameter structs, `qed_dev_eth_info`, vport update/start structs, filter parameter structs, PTP/DCB callback ops, and the `qed_eth_ops` methods (`vport_start`, `q_rx_start`, `q_tx_start`, `filter_config_*`, `tunn_config`, `ntuple_filter_config`). Dependencies are `eth_common.h`, `qed_if.h`, `qed_iov_if.h`, and Linux DCB/if_link types. Integration role is the contract between the generic `qed` core and Ethernet upper-layer driver code; risks are mostly API/semantic drift, especially around queue IDs being relative to PF/VF context and optional feature blocks under `CONFIG_DCB`/`CONFIG_QED_SRIOV`.
