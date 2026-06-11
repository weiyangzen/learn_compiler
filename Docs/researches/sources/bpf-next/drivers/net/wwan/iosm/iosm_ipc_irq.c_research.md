# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_irq.c

Source group: `group-002921-69f983e03bf1`
Grouped report: `Docs/researches/groups/group-002921-69f983e03bf1_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_irq.c`
- Purpose: implements doorbell register writes and MSI IRQ registration/dispatch for the PCIe endpoint.
- Important symbols: `ipc_doorbell_fire`, `ipc_msi_interrupt`, `ipc_acquire_irq`, `ipc_release_irq`.
- Dependencies/integration: couples PCIe BAR layout from `iosm_ipc_pcie` to the IMEM IRQ processing path; every CP->AP interrupt eventually lands in `ipc_imem_irq_process`.
- Risks/study notes: only one MSI vector is requested, so all IRQ semantics are multiplexed through the IMEM/taskqueue stack; doorbell register offsets are hardware-defined and must match `pcie.c` configuration.
