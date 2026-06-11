# Research: sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sm8350.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sm8350.h`
Purpose: SM8350 DISP_CC binding, again exposing the same broad MDSS/DP/eDP clock set as the two previous files. Integration role is unchanged: stable numeric ABI for display nodes and DISP_CC driver tables. Risk/study note: the include guard also says `SM8250`, mirroring the `sm8150` header; that copy-forward artifact is a useful clue when auditing for accidental divergence.
