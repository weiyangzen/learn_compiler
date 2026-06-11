# Research: sources/bpf-next/include/dt-bindings/clock/hix5hd2-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/hix5hd2-clock.h`
HiX5HD2 groups fixed-rate clocks, mux clocks, gate/reset IDs, composite “complex” clocks, and `HIX5HD2_NR_CLKS` 256. It is a sparse ABI where some IDs are semantic categories rather than direct hardware order, so study the large jumps (`64`, `128`, `192`) as intentional block boundaries.
