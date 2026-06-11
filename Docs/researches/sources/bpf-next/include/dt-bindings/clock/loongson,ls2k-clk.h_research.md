# Research: sources/bpf-next/include/dt-bindings/clock/loongson,ls2k-clk.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/loongson,ls2k-clk.h`
This header actually contains two related ABIs: one flat Loongson2 list of PLLs/clocks/gates and a second LS2K0300-specific set with divisors, scales, and gates. Consumers must bind to the correct derivative, and study should treat the second half as a separate clock-controller model rather than an extension of the first.
