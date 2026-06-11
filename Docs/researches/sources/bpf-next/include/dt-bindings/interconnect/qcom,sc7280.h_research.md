# Research: sources/bpf-next/include/dt-bindings/interconnect/qcom,sc7280.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sc7280.h`
Purpose: SC7280 ICC IDs; symbols: A1/A2 NOCs, QUP cores, CNOC2/CNOC3 split, DC, GEM, LPASS AG, LLCC, MNOC, CDSP, SNOC; deps: none; role: DT endpoint namespace for multiple providers; risk/study note: CNOC is explicitly split into two linked providers, so names like `CNOC2_CNOC3` are bridge endpoints, not clients.
