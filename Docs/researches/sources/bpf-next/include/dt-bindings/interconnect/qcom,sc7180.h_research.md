# Research: sources/bpf-next/include/dt-bindings/interconnect/qcom,sc7180.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sc7180.h`
Purpose: SC7180 interconnect IDs; symbols: A1/A2 NOCs, camera-uncomp, NPU/CDSP, CNOC, DC, GEM, LLCC, MNOC, NPU NOC, QUP cores, SNOC; deps: none; role: DT master/slave IDs for modern Qualcomm ICC providers; risk/study note: NPU has both data and config fabrics, so selecting the wrong provider would silently misroute requests.
