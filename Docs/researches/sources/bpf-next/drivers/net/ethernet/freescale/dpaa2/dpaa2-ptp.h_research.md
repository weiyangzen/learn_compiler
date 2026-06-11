# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-ptp.h

Source group: `group-002450-87eda60c6db1`
Grouped report: `Docs/researches/groups/group-002450-87eda60c6db1_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-ptp.h`
- Purpose: minimal shared header for the DPAA2 PTP driver.
- Important symbols: only exports `dpaa2_phc_index` and `dpaa2_ptp`, plus includes DPRTC command definitions and `ptp_qoriq` types.
- Dependencies: `linux/fsl/ptp_qoriq.h`, `dprtc.h`, `dprtc-cmd.h`.
- Integration role: lets the Ethernet datapath and ethtool timestamp-info path reference the global PTP clock object and PHC index without pulling in the PTP implementation file.
- Risks: singleton globals couple consumers to one active DPAA2 PTP instance and to probe/remove ordering.
- Study notes: mostly an integration header; the unusual include guard name `__RTC_H` is worth noting if searching for it elsewhere.
