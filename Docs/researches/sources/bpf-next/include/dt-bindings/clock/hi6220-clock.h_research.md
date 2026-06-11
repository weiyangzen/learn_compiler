# Research: sources/bpf-next/include/dt-bindings/clock/hi6220-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/hi6220-clock.h`
Hi6220 collects several providers into one header: AO, sysctrl, media, power controller, and ACPU sctrl clocks. Integration depends on the consumer binding to the right node for each domain, and the file’s mix of fixed clocks, muxes, dividers, and gates makes it useful to study per controller rather than as one flat tree.
