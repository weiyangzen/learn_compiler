# Research: sources/bpf-next/include/dt-bindings/clock/sifive-fu540-prci.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sifive-fu540-prci.h`
Minimal FU540 PRCI binding with four clock IDs for core, DDR, Ethernet/SerDes, and TL clocks. Its dependency surface is just the PRCI provider and DT clock consumers; the main study note is that these are provider-local indices, not a full SoC clock taxonomy.
