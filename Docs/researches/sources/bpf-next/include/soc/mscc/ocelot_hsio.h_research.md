# Research: sources/bpf-next/include/soc/mscc/ocelot_hsio.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/mscc/ocelot_hsio.h`
- Purpose: full register map for Ocelot HSIO/SerDes/PLL/temperature-sensor hardware.
- Important symbols: base offsets like `HSIO_PLL5G_CFG0`, `HSIO_S1G_*`, `HSIO_S6G_*`, `HSIO_HW_*`, plus thousands of field macros for PLL calibration, SerDes analog tuning, BIST, recovered clock selection, QSGMII, and temperature readout.
- Dependencies: implicit kernel bitfield macros only.
- Integration role: low-level PHY/SerDes configuration layer for switch initialization, interface mode selection, calibration, diagnostics, and board-specific tuning.
- Risks: very hardware-specific and calibration-heavy; wrong values can break link training entirely. The amount of analog-tuning surface means most safe usage should come from validated sequences elsewhere, not ad hoc composition.
- Study notes: treat it as three subdomains: global PLL/RCOMP, 1G SerDes lane controls, 6G SerDes lane controls, then small top-level HW/QSGMII/temp blocks.
