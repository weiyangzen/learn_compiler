# Research: sources/binutils-gdb/sim/common/hw-ports.c

Source group: `group-000599-c707187f4bd1`
Grouped report: `Docs/researches/groups/group-000599-c707187f4bd1_research.md`

## `sources/binutils-gdb/sim/common/hw-ports.c`
- Purpose: implements named/ranged hardware ports and the edge list used to propagate events between devices.
- Important symbols: `struct hw_port_edge`, `struct hw_port_data`, `hw_port_event`, `hw_port_attach`, `hw_port_detach`, `hw_port_traverse`, `hw_port_decode`, `hw_port_encode`, and `empty_hw_ports`.
- Dependencies/integration: every device gets a `ports_of_hw` object; device-tree parsing in `hw-tree.c` wires ports using this layer.
- Risks/study notes: `hw_port_event` aborts if no edge is attached, so open outputs are treated as configuration errors; `detach_hw_port_edge` never advances through the linked list on a non-match, which would hang unless the first edge matches.
