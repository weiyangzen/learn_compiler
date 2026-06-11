# Research: sources/bpf-next/drivers/net/ethernet/cavium/thunder/nic_main.c

Source group: `group-002426-c39d5d394b2f`
Grouped report: `Docs/researches/groups/group-002426-c39d5d394b2f_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/thunder/nic_main.c`
- Purpose: Thunder NIC PF driver implementing hardware init, SR-IOV bring-up, VF mailbox service, scheduling/channel configuration, and mailbox interrupt handling.
- Important flow: `nic_probe()` enables PCI, maps PF BAR, derives node ID, loads hardware capabilities, initializes hardware, builds VF-to-LMAC mapping, registers mailbox MSI-X, and enables SR-IOV. Runtime VF control is largely handled through `nic_handle_mbx_intr()` dispatch.
- Hardware/config: `struct hw_info` captures per-chip resource geometry; `nic_get_hw_info()` branches by subsystem ID; `nic_init_hw()` programs core PF config, backpressure, PKIND defaults, timer config, VLAN stripping, and minimum drop level. `nic_set_lmac_vf_mapping()` assigns VFs to BGX/LMAC interfaces and credits.
- Mailbox/control plane: PF responds to VF READY/ACK/NACK, queue config, CPI/RSS config, MAC/MTU changes, loopback, pause frame config, timestamp enable, multicast/xcast mode, stats reset, and link-status requests. `nic_send_msg_to_vf()` handles pass1 vs later mailbox write ordering.
- Dependencies/integration: uses register offsets from `nic_reg.h`, BGX helpers from `thunder_bgx.h`, Linux PCI/SR-IOV/MSI-X, and the mailbox ABI from `nic.h`. It is control-plane only; actual VF dataplane lives in other files.
- Risks: mailbox handler is large and mixes validation, register programming, and VF bookkeeping; a bad message or partial state can affect per-VF hardware state. Several routines assume visible VF-to-LMAC mappings and chip capabilities remain consistent after probe. `nic_rcv_queue_sw_sync()` busy-waits on a hardware-done bit with a finite decrement loop.
- Study notes: start from `nic_handle_mbx_intr()` to understand PF responsibilities; then inspect `nic_config_cpi()`, `nic_config_rss()`, and `nic_tx_channel_cfg()` for the queueing/scheduler model.
