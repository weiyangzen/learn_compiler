# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/pci.c

Source group: `group-002735-2d5f2504f567`
Grouped report: `Docs/researches/groups/group-002735-2d5f2504f567_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/pci.c`
- Purpose: main PCI transport driver for ath11k devices; owns probe/remove, BAR mapping, MSI allocation, power/reset sequencing, MHI startup, IRQ configuration, suspend/resume, and optional firmware coredump packaging.
- Important symbols/config: supported PCI IDs (`QCA6390`, `QCN9074`, `WCN6855`); DMA masks; device-specific `ath11k_pci_ops_*`; one-vector fallback `msi_config_one_msi`; reset helpers like `ath11k_pci_sw_reset()` and ASPM handling flags.
- Dependencies: Linux PCI/MSI/PM APIs, ath11k core/HIF/MHI/PCIC/QMI/HAL/CE, device-tree `memory-region` detection, workqueues, and devcoredump support when enabled.
- Integration role: `ath11k_pci_probe()` wires the whole stack in order: claim device, identify hw revision, init MSI config, pre-init core, register MHI, init SRNG/CE/IRQ, then `ath11k_core_init()` and optional cold-boot firmware reset. HIF ops exported here are the transport backend used by core code.
- Risks/study notes: initialization and teardown are highly ordered and error-path heavy. Single-MSI fallback materially changes behavior: shared/non-balancing IRQs, ASPM kept disabled, and transport wake behavior differs. The coredump path concatenates MHI paging/RDDM plus QMI memory segments into an ath11k-specific TLV file format.
