# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-ptp.c

Source group: `group-002450-87eda60c6db1`
Grouped report: `Docs/researches/groups/group-002450-87eda60c6db1_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-ptp.c`
- Purpose: DPAA2 PTP clock driver for the DPRTC management object. It creates the shared `ptp_qoriq` clock used by the Ethernet driver for timestamping.
- Important symbols: `dpaa2_ptp_caps` defines clock capabilities; `dpaa2_ptp_enable` toggles PPS/external timestamp interrupt mask bits; `dpaa2_ptp_probe/remove` allocate the MC portal, open DPRTC, map registers from the `fsl,dpaa2-ptp` DT node, register IRQs, initialize `ptp_qoriq`, and publish globals `dpaa2_ptp` and `dpaa2_phc_index`.
- Dependencies/configuration: depends on MC DPRTC APIs, device tree node `"fsl,dpaa2-ptp"`, `ptp_qoriq` support, and threaded IRQ handling. The Ethernet driver consumes the exported globals rather than directly binding this device.
- Integration role: provides the hardware clock and interrupt-driven PPS/EXTTS event delivery used by DPAA2 Ethernet timestamping paths.
- Risks: probe succeeds only if both the DPRTC object and the DT MMIO node are available; globals mean consumers depend on singleton-style initialization order; IRQ enable/mask/state handling errors would break PTP events even if the clock probes.
- Study notes: short file, but important for understanding why `dpaa2-eth.c` gates HW timestamping on `dpaa2_ptp` and why one-step code reads time through `dpaa2_ptp->caps.gettime64`.
