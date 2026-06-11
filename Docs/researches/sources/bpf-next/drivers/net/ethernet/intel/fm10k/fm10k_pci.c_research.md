# Research: sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_pci.c

Source group: `group-002484-54edfbd4f617`
Grouped report: `Docs/researches/groups/group-002484-54edfbd4f617_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_pci.c`
- Purpose: PCI driver glue and lifecycle orchestration, including probe/remove, MSI-X/IRQ hookup, service and MAC/VLAN workqueues, reset/suspend/error-recovery flows, register access helpers, mailbox IRQ handlers, queue-ring register programming, and device bring-up/down.
- Important symbols/configuration: `fm10k_probe` allocates netdev/MMIO, initializes software/hardware state, sets up queueing and mailbox IRQs, then registers the netdev; `fm10k_prepare_for_reset` + `fm10k_handle_reset` are the central reset pipeline; service processing is split across `fm10k_service_task`, `fm10k_watchdog_subtask`, `fm10k_mbx_subtask`, and `fm10k_check_hang_subtask`; runtime configuration of descriptors happens in `fm10k_configure_tx/rx_ring` and `fm10k_configure_dglort`.
- Dependencies: depends on PCI core, MSI-X, PM/error-recovery callbacks, workqueues/timers, mailbox transport, SR-IOV helpers, and MAC/IOV op tables supplied through `fm10k_info` / `struct fm10k_hw`.
- Integration role: this file is the top-level coordinator tying together module load, hardware reset/init, interrupt routing, mailbox service, queue programming, netdev registration, and recovery from suspend or PCIe failure.
- Risks and study notes: several paths manipulate the same reset state bits from timer/work/IRQ/PCI recovery contexts, so ordering around `__FM10K_RESETTING`, `__FM10K_SERVICE_SCHED`, and MAC/VLAN scheduler bits is critical; `fm10k_read_reg` treats all-ones MMIO reads as link loss and detaches the netdev; queue/IRQ setup order during probe and reset is deliberate because mailbox IRQs can schedule service work early.
