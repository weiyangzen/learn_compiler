# Research: sources/bpf-next/include/dt-bindings/clock/amlogic,t7-scmi.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/amlogic,t7-scmi.h`
SCMI-exposed T7 top-level clock IDs for firmware-managed PLL, fclk, system, AXI, and CPU/A73 clocks. It integrates as a firmware ABI rather than a direct MMIO provider contract; the key study note is that these numbers must stay synchronized with the SCMI server/firmware tables, not just kernel code.
