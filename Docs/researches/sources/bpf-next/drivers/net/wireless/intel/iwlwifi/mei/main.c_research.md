# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/main.c

Source group: `group-002810-c4d2d501f377`
Grouped report: `Docs/researches/groups/group-002810-c4d2d501f377_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/main.c`
Implements the MEI-side SAP transport and lifecycle for `iwlwifi`: shared DMA memory setup, SAP/ME handshakes, ownership arbitration, packet ring movement, cached state replay, debugfs, and exported APIs like `iwl_mei_get_nvm()`, `iwl_mei_get_ownership()`, and `iwl_mei_host_associated()`. Core state lives in singleton globals plus `struct iwl_mei`/`struct iwl_mei_cache`; synchronization mixes `iwl_mei_mutex`, `data_q_lock`, RCU, waitqueues, and workqueues (`send_csa_msg_wk`, `netdev_work`, `ownership_dwork`), and the file depends heavily on MEI client APIs, netdev RX handlers, and SAP layouts from `sap.h`.

Integration-wise this is the bridge between host `iwlwifi` and CSME firmware: it bootstraps SAP, mirrors host config into cached notifications, routes RX/TX packets through shared rings, and reacts to CSME control messages such as AMT state, filters, ownership transfer, PLDR, and NVM delivery. Risks/study notes: the singleton design forbids multiple instances; teardown ordering is subtle and explicitly tries to avoid ABBA, stale netdev pointers, and MEI RX races; and `iwl_mei_send_sap_msg_payload()` appears to call `iwl_mei_write_cyclic_buf()` with `q_head` in the `cldev` slot, which is a notable type/bug smell worth verifying against the real tree.
