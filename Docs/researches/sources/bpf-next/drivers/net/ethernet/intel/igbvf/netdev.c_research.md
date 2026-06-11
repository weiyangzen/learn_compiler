# Research: sources/bpf-next/drivers/net/ethernet/intel/igbvf/netdev.c

Source group: `group-002515-f4fa8c11772b`
Grouped report: `Docs/researches/groups/group-002515-f4fa8c11772b_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igbvf/netdev.c`
- Purpose: main VF network driver implementation: PCI probe/remove, open/close, ring allocation and cleanup, RX/TX data paths, interrupt setup, NAPI polling, watchdog/reset handling, VLAN/unicast/multicast programming, MTU changes, suspend/resume, and PCI error recovery.
- Important symbols/config: `igbvf_{open,close,up,down,reinit_locked}`, `igbvf_{setup,free}_{tx,rx}_resources`, `igbvf_clean_{rx,tx}_irq`, `igbvf_xmit_frame_ring_adv()`, `igbvf_reset()`, `igbvf_watchdog_task()`, and MSI-X helpers (`igbvf_request_msix`, `igbvf_configure_msix`).
- Dependencies/integration role: central integration unit tying Linux netdev/NAPI/PCI APIs to `vf.c` hardware ops and `mbx.c` mailbox transport. It programs queue registers from `regs.h`, interprets descriptor formats from `vf.h`, and installs ethtool ops from `ethtool.c`.
- Risks/study notes: many control paths rely on `__IGBVF_RESETTING` for serialization; TX and RX each use a single active queue/vector in visible code; receive path supports header split with page recycling, which complicates DMA/unmap ownership; link state is PF-mediated and watchdog-triggered resets flush stuck TX when link disappears.
