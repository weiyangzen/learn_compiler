# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/global1.h

Source group: `group-002371-8917afd17c1a`
Grouped report: `Docs/researches/groups/group-002371-8917afd17c1a_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/global1.h`
- Purpose: register map and function declarations for Global1.
- Important symbols: dense macro set for status, control, VTU/STU, ATU, monitor, control2, and statistics registers; function prototypes cover both low-level access and higher-level ATU/VTU/STU operations.
- Integration: acts as the ABI between Global1 implementation files and consumers like devlink, hwtstamp, and interrupt handlers.
- Risks and study notes: this header encodes chipset-family variation mostly through macro names and multiple function variants, so understanding which op table picks which helper is essential when tracing behavior.
