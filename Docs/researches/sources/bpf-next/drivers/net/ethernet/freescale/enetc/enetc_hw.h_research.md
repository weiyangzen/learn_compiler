# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_hw.h

Source group: `group-002453-a998e19a65d5`
Grouped report: `Docs/researches/groups/group-002453-a998e19a65d5_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_hw.h`
- Purpose: central ENETC hardware ABI header: register offsets, bitfields, descriptor layouts, helper macros, inline MMIO accessors, and shared command structures.
- Important symbols/configuration: defines SI/port/global register blocks, BDR register macros, rev identifiers (`ENETC_REV_1_0`, `ENETC_REV_4_1`, `ENETC_REV_4_3`), MAC/port counters, MMCSR/QBU fields, CBD formats (`struct enetc_cbd`, `struct enetc_cmd_rfse`), TX/RX BD unions, and helper accessors like `enetc_port_rd()`, `enetc_txbdr_wr()`, `enetc_load_primary_mac_addr()`.
- Dependencies/integration: included across essentially the whole ENETC driver family; MDIO erratum handling is embedded here via `enetc_mdio_lock` and `enetc_has_err050089`; newer ENETC4 code still reuses older generic helpers where register layout allows it.
- Risks/study notes: this header mixes rev1 and rev4 definitions, so call sites must select the right constants; some helpers use raw MMIO without endian/unaligned wrappers because hardware ABI is fixed; descriptor unions and bit encodings are ABI-critical and any structural drift would break firmware/hardware interaction.
