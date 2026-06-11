# Research: sources/bpf-next/drivers/net/phy/mscc/mscc.h

Source group: `group-002697-22c5d80705b2`
Grouped report: `Docs/researches/groups/group-002697-22c5d80705b2_research.md`

## `sources/bpf-next/drivers/net/phy/mscc/mscc.h`
- Purpose: central hardware-definition header for Microsemi/MSCC VSC85xx PHYs, including register/page constants, firmware names, shared private structs, and cross-object function prototypes.
- Important symbols: page selectors like `MSCC_PHY_PAGE_*`; register/bit definitions for MAC interface selection, interrupt masks, WOL, GPIO/microcontroller patch RAM, CSR/MCB access, and token-ring/test pages; `struct vsc8531_private` holds LED, MACsec, timestamping, queue, and locking state.
- Dependencies: conditionally includes `mscc_macsec.h`; conditionally exposes real or stub timestamping/MACsec function prototypes based on `CONFIG_MACSEC` and `CONFIG_NETWORK_PHY_TIMESTAMPING`.
- Integration role: acts as the ABI-like contract among `mscc_main.o`, `mscc_serdes.o`, optional MACsec/PTP objects, and any shared register block headers. The `vsc8531_private` layout is especially important because it spans multiple optional subsystems.
- Risks: this header centralizes many unrelated hardware blocks and compile-time feature paths, so structure/layout changes have broad blast radius; raw numeric register definitions and page conventions are easy to misuse without the matching implementation context.
- Study notes: the timestamping-related fields in `struct vsc8531_private` show that MSCC PHY timestamping is per-PHY but partly shared across paired PHYs and common GPIO state.
