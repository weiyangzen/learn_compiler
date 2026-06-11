# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/Makefile

Source group: `group-002592-521b2b087bae`
Grouped report: `Docs/researches/groups/group-002592-521b2b087bae_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/Makefile`
Purpose: object composition for the Sparx5 driver family. Important configuration: `sparx5-switch-y` pulls in the core switch, VLAN, FDMA, PTP, TC, VCAP, QoS, policing, and mirror code; `CONFIG_SPARX5_DCB` and `CONFIG_DEBUG_FS` add optional objects; `CONFIG_LAN969X_SWITCH` appends LAN969x-specific objects such as `lan969x.o`, `lan969x_fdma.o`, `lan969x_vcap_impl.o`. Dependencies/integration: include paths explicitly expose shared `vcap` and `fdma` headers from sibling driver directories. Study note: LAN969x reuses the same final module target `sparx5-switch.o`, so symbol boundaries are compile-time, not modular.
