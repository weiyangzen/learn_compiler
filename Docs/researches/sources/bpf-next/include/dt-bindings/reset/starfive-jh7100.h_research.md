# Research: sources/bpf-next/include/dt-bindings/reset/starfive-jh7100.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/starfive-jh7100.h`
Purpose: StarFive JH7100 reset binding for a single large namespace covering CPU, DMA/NOC, media, DDR, DSP, USB, NN, VIN/VOUT, and low-speed peripherals. Important symbols use `RST` vs `RSTN` naming to reflect polarity/semantics. Dependencies/integration: consumed by the JH7100 reset provider with `JH7100_RSTN_END` as size marker. Risks/study notes: active-low-looking `RSTN` names dominate; any conversion to generic names in code review would risk ABI churn.
