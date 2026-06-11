# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sm8550-camcc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8550-camcc.h`
Purpose: SM8550 camera CC binding. It scales the SM8450-style dedicated camera CC up further with CRE, DRV, more CCI and CSI timer/PHY instances, DSP-source clocks, many PLL outputs, SFE/SBI/IPE/IFE/BPS domains, resets, and GDSCs. Risk: the namespace is very large and highly repetitive, so instance-number mistakes are the dominant ABI hazard.
