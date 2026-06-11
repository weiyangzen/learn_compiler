# Research: sources/bpf-next/include/dt-bindings/clock/amlogic,c3-scmi-clkc.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/amlogic,c3-scmi-clkc.h`
Firmware-managed C3 clock IDs exposed through SCMI rather than direct register programming. Integration role is cross-boundary ABI between kernel SCMI clients and firmware tables; the risk is stronger than normal DT headers because renumbering requires firmware and kernel to move together.
