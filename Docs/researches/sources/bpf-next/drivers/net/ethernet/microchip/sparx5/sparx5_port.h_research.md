# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_port.h

Source group: `group-002594-7a376fdc1e62`
Grouped report: `Docs/researches/groups/group-002594-7a376fdc1e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_port.h`
- Purpose: port-facing public header with port-type helpers, device mapping helpers, status/QoS data structures, and function declarations for the port subsystem.
- Important symbols: inline classifiers `sparx5_port_is_{2g5,5g,10g,25g}`; device-target selection `sparx5_to_high_dev()` / `sparx5_to_pcs_dev()`; QoS map/container structs; `struct sparx5_port_status`.
- Dependencies: `sparx5_main.h` for core types and constants like `SPX5_PRIOS`.
- Integration role: shared contract between port, netdev, phylink, QoS, and other driver components; encodes how logical port numbers map onto hardware block families.
- Risks: `sparx5_port_is_rgmii()` is hardcoded `false`, so any future RGMII support requires replacing assumptions across callers; mapping helpers encode specific port-number topology and are easy to misuse on new silicon.
- Study notes: `sparx5_port_dev_index()` delegates to chip ops instead of using the static `sparx5_port_dev_mapping()` helper, suggesting variant-specific mapping overrides.
