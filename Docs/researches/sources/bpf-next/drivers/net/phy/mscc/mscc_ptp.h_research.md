# Research: sources/bpf-next/drivers/net/phy/mscc/mscc_ptp.h

Source group: `group-002698-56595c8780e7`
Grouped report: `Docs/researches/groups/group-002698-56595c8780e7_research.md`

## `sources/bpf-next/drivers/net/phy/mscc/mscc_ptp.h`
- Purpose: hardware description header for the VSC85xx 1588 block. It defines BIU/CSR access registers, analyzer flow registers, latency/timestamp control fields, interrupt bits, FIFO layouts, and small helper structs for PTP header parsing and FIFO decoding.
- Important symbols: `MSCC_PHY_TS_BIU_ADDR_CNTL` and `BIU_*` macros describe CSR transport; `PTP_ANALYZER_MODE_*`, `MSCC_ANA_*`, and `PTP_FLOW_*` define the packet-classification/action pipeline; `struct vsc85xx_ptphdr` models the on-wire PTPv2 header subset the driver reads/writes; `struct vsc85xx_ptp` is the runtime container used by `mscc_ptp.c`.
- Dependencies: kernel bitfield macros and network types through transitive includes in the C file; no direct function logic here beyond layout/constant definitions.
- Integration role: shared register/ABI layer for the timestamping implementation. It is the reference for decoding what the PTP init and reconfiguration code actually programs.
- Risks: packed structs plus a 48-bit bitfield in `struct vsc85xx_ts_fifo` make layout assumptions very architecture/compiler sensitive; several macros encode offsets and widths directly, so off-by-one mistakes here would silently corrupt hardware programming.
- Study notes: the header exposes the driver’s mental model of the 1588 block: BIU access -> comparator stages -> PTP action engine -> FIFO/PHC control. When reading `mscc_ptp.c`, keep this file open to map register families to pipeline stages.
