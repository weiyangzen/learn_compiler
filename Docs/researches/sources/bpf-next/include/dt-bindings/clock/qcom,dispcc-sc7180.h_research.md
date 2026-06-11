# Research: sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sc7180.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sc7180.h`
Purpose: SC7180 DISP_CC binding. It adds DP auxiliary/crypto/link/pixel clocks, RSCC clocks, rotator clocks, a PLL even output, plus two resets and one MDSS GDSC. Integration: display and DP nodes consume these constants against the SC7180 DISP_CC driver. Risk/study note: several DP clocks come in source/divider/interface variants, so reviewing the downstream driver’s parent relationships is important.
