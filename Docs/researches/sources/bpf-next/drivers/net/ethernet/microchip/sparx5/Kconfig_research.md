# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/Kconfig

Source group: `group-002592-521b2b087bae`
Grouped report: `Docs/researches/groups/group-002592-521b2b087bae_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/Kconfig`
Purpose: build-time feature gating for Sparx5 and LAN969x switch drivers. Important configuration: `SPARX5_SWITCH` selects `PHYLINK`, `VCAP`, `FDMA`, `PHY_SPARX5_SERDES`, and `RESET_CONTROLLER`; `SPARX5_DCB` is optional but defaults `y`; `LAN969X_SWITCH` depends on `SPARX5_SWITCH` and selects `PAGE_POOL`. Integration role: this file determines which object groups in the Makefile are compiled and exposes LAN969x as a Sparx5-family specialization. Study note: LAN969x is not a standalone driver config here; it layers on the Sparx5 core.
