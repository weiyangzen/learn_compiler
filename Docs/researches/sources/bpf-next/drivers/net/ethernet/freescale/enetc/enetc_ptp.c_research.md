# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_ptp.c

Source group: `group-002453-a998e19a65d5`
Grouped report: `Docs/researches/groups/group-002453-a998e19a65d5_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_ptp.c`
- Purpose: PCI driver for the ENETC PTP clock device using the `ptp_qoriq` support library.
- Important symbols/configuration: `enetc_ptp_caps` describes supported timestamping/clock operations; `enetc_ptp_probe()` enables the PCI function, sets DMA mask, requests memory, maps BAR0, allocates one MSI-X vector, requests IRQ, and calls `ptp_qoriq_init()`; `enetc_ptp_remove()` frees the clock and PCI resources.
- Dependencies/integration: separate PCI function matched on `ENETC_DEV_ID_PTP`; other ethtool paths discover the PHC index indirectly via OF or PCI topology rather than calling into this file.
- Risks/study notes: probe skips disabled OF nodes; only one IRQ vector is allocated; the file is self-contained and does not participate in the PF/VF netdev lifecycle.
