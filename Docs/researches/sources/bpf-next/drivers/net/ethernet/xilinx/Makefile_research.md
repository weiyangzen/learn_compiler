# Research: sources/bpf-next/drivers/net/ethernet/xilinx/Makefile

Source group: `group-002675-c6eac9e35df6`
Grouped report: `Docs/researches/groups/group-002675-c6eac9e35df6_research.md`

## `sources/bpf-next/drivers/net/ethernet/xilinx/Makefile`
Purpose: build rules for Xilinx Ethernet drivers.

Important symbols/configuration:
- `ll_temac` is built from `ll_temac_main.o` and `ll_temac_mdio.o`.
- `xilinx_emac` is built from `xilinx_axienet_main.o` and `xilinx_axienet_mdio.o`.
- `xilinx_emaclite.o` is standalone.

Dependencies:
- Mirrors Kconfig symbols.

Integration role:
- Shows LL TEMAC and AXI Ethernet are split into main datapath and MDIO support objects.

Risks:
- The comment says “Xilink”, but that is cosmetic only.

Study notes:
- Useful for understanding module boundaries before diving into headers/source.
