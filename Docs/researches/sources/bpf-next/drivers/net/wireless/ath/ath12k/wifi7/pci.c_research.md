# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/pci.c

Source group: `group-002744-340014469737`
Grouped report: `Docs/researches/groups/group-002744-340014469737_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/pci.c`
- Purpose: Wi-Fi 7 PCI bus binding, including device IDs, MSI layout, per-device probe logic, and driver registration hooks.
- Important symbols: device IDs `QCN9274_DEVICE_ID`, `WCN7850_DEVICE_ID`, `QCC2072_DEVICE_ID`; `ath12k_wifi7_msi_config`; wake/release ops for WCN7850-family; `ath12k_wifi7_pci_probe()`; `ath12k_wifi7_pci_init()/exit()`.
- Dependencies: generic ath12k PCI/core/HIF/MHI/HAL/DP code plus local Wi-Fi 7 headers.
- Integration role: maps PCI IDs to ath12k Wi-Fi 7 hardware revisions, configures bus policy such as static windowing, BDF search mode, memory mode, and then hands off to `ath12k_wifi7_hw_init()`.
- Risks: hardware-version detection is asymmetric: QCN9274/WCN7850 read TCSR, QCC2072 hardcodes a single revision. Probe assumes `pci_get_drvdata()` already returns an initialized `ath12k_base`; if lifecycle changes, this fails early. Window-register address selection is device-specific and critical.
- Study notes: the PCI code mostly selects policy, not datapath behavior. The MSI config is shared across devices in this subset despite differing ring topologies.
