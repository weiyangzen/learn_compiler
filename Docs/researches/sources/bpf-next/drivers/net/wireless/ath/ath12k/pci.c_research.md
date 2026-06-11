# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/pci.c

Source group: `group-002741-0b2189fef0fb`
Grouped report: `Docs/researches/groups/group-002741-0b2189fef0fb_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/pci.c`
- Purpose: primary PCI transport implementation for ath12k: BAR claiming, register windowing, MSI/IRQ setup, CE/DP interrupt handling, reset/power sequencing, MHI bring-up/teardown, coredump download, PM hooks, and PCI driver registration.
- Important symbols/config: windowing macros and `ath12k_pci_read32()/write32()`, MSI layouts (`msi_config_one_msi`, `irq_name[]`), reset helpers (`ath12k_pci_sw_reset`, `ath12k_pci_soc_global_reset`), IRQ paths for CE and DP/NAPI, `ath12k_pci_power_up()/power_down()`, and probe/remove/shutdown/PM entry points.
- Dependencies/integration/risk notes: tightly coupled to `core`, `hal`, `ce`, `mhi`, QMI CE config, PCI subsystem, and NAPI; it is the hub that wires transport to higher layers through `ath12k_hif_ops`. Key risks are register-window correctness, ASPM/MSI corner cases, wake/release around accesses past `ACCESS_ALWAYS_OFF`, error-unwind complexity in probe, and lifetime ordering across reset, MHI, IRQs, and workqueues; the coredump path also assumes MHI image metadata is populated.
