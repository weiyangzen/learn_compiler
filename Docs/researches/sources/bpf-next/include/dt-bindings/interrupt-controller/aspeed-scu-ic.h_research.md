# Research: sources/bpf-next/include/dt-bindings/interrupt-controller/aspeed-scu-ic.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/interrupt-controller/aspeed-scu-ic.h`
Purpose: interrupt cause IDs for Aspeed SCU interrupt controllers across AST2500/2600/2700 families. The file groups causes by SoC and controller instance (`IC0`..`IC3`), covering reset edges, PCIe PERST/RCRST, VGA changes, LPC reset, and MSI issue. No includes; used by SCU-IC DT nodes/drivers. Risks/study notes: numeric positions are intentionally instance-specific and reused across families, so mixing AST generations or controller instances will silently misroute events.
