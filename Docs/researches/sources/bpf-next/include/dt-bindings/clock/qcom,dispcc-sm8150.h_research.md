# Research: sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sm8150.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sm8150.h`
Purpose: display binding for SM8150. It enumerates dual-byte, dual-esc, dual-pclk, DP plus EDP clocks, two PLLs, RSCC reset, and a single `MDSS_GDSC`. Integration: MDSS/DP/eDP nodes depend on this exact numbering. Risk/study note: the include guard names mention `SM8250` even though the filename is `sm8150`, which is harmless if unique in this translation unit but is worth noticing during header hygiene review.
