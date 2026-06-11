# Research: sources/bpf-next/drivers/net/dsa/lantiq/mxl-gsw1xx.h

Source group: `group-002366-c80d3bd41f47`
Grouped report: `Docs/researches/groups/group-002366-c80d3bd41f47_research.md`

## `sources/bpf-next/drivers/net/dsa/lantiq/mxl-gsw1xx.h`
- Purpose: standalone GSW1xx register definition header.
- Important symbols:
  - Port-count and special-port constants (`GSW1XX_MII_PORT`, `GSW1XX_SGMII_PORT`).
  - SGMII PCS/TBI/PHY register definitions, GPIO mux registers, shell ID/reset fields, RGMII slew control, and clock/NCO settings.
  - `GSW1XX_SMDIO_BADR_UNKNOWN` and base addresses for the different internal register windows.
- Dependencies/integration:
  - Consumed only by `mxl-gsw1xx.c` in this subset.
- Risks:
  - Many defines are shell/PCS-specific and separate from the generic GSWIP register space; mixing the two address domains would be easy to do incorrectly.
- Study notes:
  - Use this alongside the PCS code; most “magic numbers” in `mxl-gsw1xx.c` resolve here.
