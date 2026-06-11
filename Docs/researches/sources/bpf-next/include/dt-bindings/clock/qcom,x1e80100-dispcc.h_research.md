# Research: sources/bpf-next/include/dt-bindings/clock/qcom,x1e80100-dispcc.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,x1e80100-dispcc.h`
Purpose: X1E80100 display clock binding. Key symbols: MDSS, DPTX0-3, MDP, PCLK, RSCC, PLL, sleep/XO clocks plus resets and GDSCs; extra reset IDs cover DPTX USB-router link interfaces. Dependencies: none. Integration: close to SM8650 layout but with extra per-link areset controls. Risks/study: these added areset IDs are easy to miss when porting from phone SoCs.
