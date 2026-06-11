# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sa8775p-dispcc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sa8775p-dispcc.h`
Purpose: SA8775P display CC binding for both DISP_CC_0/1 instances. It exposes a rich MDSS namespace with dual byte lanes, two DP transmitters, multiple pixel outputs, core/RSCC clocks, two GDSCs, and resets; the “MDSS_DISP_CC_” prefix avoids provider ambiguity. Risk: one header serves two instances, so DTS must pair indices with the right controller instance node.
