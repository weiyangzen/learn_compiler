# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/pcic.c

Source group: `group-002735-2d5f2504f567`
Grouped report: `Docs/researches/groups/group-002735-2d5f2504f567_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/pcic.c`
- Purpose: common PCIe transport plumbing below `pci.c`: MSI user assignment, windowed MMIO access, CE/DP IRQ setup, NAPI/tasklet interrupt servicing, and service-to-CE mapping.
- Important symbols/config: static `ath11k_msi_config[]` per hardware revision; IRQ name table; `ATH11K_FLAG_MULTI_MSI_VECTORS` gates many behaviors; exported accessors `ath11k_pcic_read32/write32/read`.
- Dependencies: ath11k core/CE/DP/debug infrastructure, Linux IRQ/NAPI/tasklet APIs, and the PCI ops registered by `pci.c`.
- Integration role: gives the HIF layer consistent read/write and IRQ-management primitives. `ath11k_pcic_config_irq()` sets CE interrupts first, then DP/ext groups; `ath11k_pcic_start()` marks device init complete and posts CE RX buffers.
- Risks/study notes: wakeup-on-register-access is conditional on `ATH11K_FLAG_DEVICE_INIT_DONE` and high offsets; failed wake still allows reads for crash diagnostics. IRQ enable/disable paths differ sharply between multi-vector and single-vector modes, so debugging interrupt issues requires tracking that flag first.
