# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/ixgbevf_main.c

Source group: `group-002525-5ead00072d10`
Grouped report: `Docs/researches/groups/group-002525-5ead00072d10_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/ixgbevf_main.c`
Purpose: the main Intel `ixgbevf` VF netdev driver implementation. It owns PCI probe/remove, netdev lifecycle, MSI-X/NAPI setup, Tx/Rx datapaths, XDP fast path, reset/watchdog work, queue/ring allocation, and stats.

Important symbols/configuration: `ixgbevf_pci_tbl`, `ixgbevf_probe/remove`, `ixgbevf_open/close`, `ixgbevf_up/down/reinit_locked/reset`, `ixgbevf_clean_rx_irq`, `ixgbevf_clean_tx_irq`, `ixgbevf_xmit_frame_ring`, `ixgbevf_xdp_setup`, `ixgbevf_service_task`, queue/vector allocators, dynamic ITR (`ixgbevf_set_itr`). Module param `debug`; PF/VF capability negotiation feeds MTU, RSS, IPsec, ESX mailbox, queue counts.

Dependencies: Linux PCI/netdev/NAPI/DMA/XDP/BPF APIs; register access and mailbox/mac-op abstractions from `vf.h`/`vf.c` and `mbx.*`; device register macros from `regs.h`; external helpers such as IPsec and ethtool ops from other driver files not shown.

Integration role: top-level orchestration layer between Linux networking and VF hardware/PF mailbox policy. `hw->mac.ops.*` hides PF/Hyper-V differences, while this file drives queue state, interrupts, and packet handling.

Risks: heavy concurrency and state-bit coupling (`__IXGBEVF_*`), many ordering barriers around descriptors and queue wakeups, DMA map/unmap correctness, partial-frame/XDP/legacy-Rx branching, and fatal dependence on MSI-X availability. Reconfiguration paths (`XDP`, queue reset, MTU change, suspend/resume, PCI error recovery) are particularly sensitive.

Study notes: read as four flows: `probe -> sw_init -> interrupt scheme -> register_netdev`; `open -> setup resources -> configure -> request_irq -> up_complete`; NAPI poll with Rx page reuse/build_skb/XDP; service workqueue for reset/watchdog/hang detection.
