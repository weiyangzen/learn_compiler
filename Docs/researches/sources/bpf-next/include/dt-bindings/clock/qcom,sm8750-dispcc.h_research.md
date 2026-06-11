# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sm8750-dispcc.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8750-dispcc.h`
Purpose: SM8750 display clock binding. Key symbols: expands MDSS/DPTX families with `ESYNC*`, `PCLK2`, `OSC`, and `PLL2`, plus resets and two GDSCs. Dependencies: none. Integration: newer display topology than SM8650, especially around sync/pixel output resources. Risks/study: same flat ABI hazard as other QCOM headers; compare extra sync and oscillator paths to SM8650 for deltas.
