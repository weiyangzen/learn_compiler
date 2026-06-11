# Research: sources/bpf-next/include/dt-bindings/clock/qcom,lpassaudiocc-sc7280.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,lpassaudiocc-sc7280.h`
- SC7280 LPASS audio binding that actually contains three namespaces: `LPASS_AUDIO_CC` clocks, LPASS audio CSR register IDs, and `LPASS_AON_CC` clocks plus one AON GDSC.
- The overlapping zero-based numbering across those namespaces is the key risk. DT consumers must know which provider/API they are targeting before using an index.
