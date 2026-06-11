# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/ahb.c

Source group: `group-002729-2ac2fc84fba6`
Grouped report: `Docs/researches/groups/group-002729-2ac2fc84fba6_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/ahb.c`
- Purpose: AHB platform/bus glue for ath11k. It matches DT compatibles, selects HIF/PCI-op variants by `hw_rev`, powers firmware via `remoteproc`, maps memory/MSI resources, configures CE and datapath IRQs, and owns probe/remove/shutdown sequencing.
- Important symbols/config: `ath11k_ahb_of_match`; `irq_name[]` and `enum ext_irq_num` define the IRQ namespace shared with platform IRQ lookup; WCN6750-specific windowed register access (`ath11k_ahb_get_window_start_wcn6750`, `*_window_{read,write}32`) and hybrid-bus MSI setup (`ath11k_ahb_setup_msi_resources`) bridge AHB-hosted devices to PCI-like datapath code; `ath11k_ahb_hif_ops_ipq8074` vs `ath11k_ahb_hif_ops_wcn6750` switch whole transport behavior.
- Dependencies: Linux platform/OF/remoteproc/IOMMU/SMEM APIs plus ath11k core/HIF/QMI/HAL/CE/PCIC code. It relies heavily on `ab->hw_params` from `core.c` for CE counts, ring masks, CE IE register addresses, firmware-memory model, suspend support, and hybrid-bus behavior.
- Integration role: This is the top-level constructor/destructor for AHB devices. Probe flows through `ath11k_core_alloc` -> `ath11k_core_pre_init` -> resource setup -> CE/HAL setup -> `ath11k_core_init` -> IRQ registration. Suspend/resume for WCN6750 uses SMEM SMP2P messages and CE wake IRQs. Removal tears down QMI/core/debugfs/firmware resources in bus-aware order.
- Risks: `ath11k_ahb_config_ext_irq()` logs `request_irq()` failures but does not unwind or fail the function, so callers can proceed with partially configured external IRQs. IRQ/resource setup spans many subsystems; ordering mistakes would be high impact. The suspend path assumes `device_may_wakeup()` and valid wake IRQ indexing into PCI-style CE IRQ constants even on hybrid AHB hardware.
- Study notes: Trace `ath11k_ahb_probe()` first, then `ath11k_ahb_config_irq()`, then WCN6750-only branches (`hybrid_bus_type`, MSI helpers, static window access, SMP2P suspend/resume). The CE/external IRQ split is central to understanding runtime servicing.
