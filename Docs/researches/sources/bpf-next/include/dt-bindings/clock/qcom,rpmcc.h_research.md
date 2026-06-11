# Research: sources/bpf-next/include/dt-bindings/clock/qcom,rpmcc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,rpmcc.h`
Purpose: binding IDs for RPM- and SMD RPM-controlled clocks. The file is split into classic RPM clocks and a separate SMD RPM namespace, covering fabric, XO/CXO, BIMC/NOC, RF/BB/divider/pin clocks and later accelerator/security clocks. Study note: the two namespaces both start at zero and are not interchangeable; consumers must bind to the correct provider type.
