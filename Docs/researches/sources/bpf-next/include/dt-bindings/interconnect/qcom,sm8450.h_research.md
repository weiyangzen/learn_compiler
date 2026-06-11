# Research: sources/bpf-next/include/dt-bindings/interconnect/qcom,sm8450.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sm8450.h`
Purpose: SM8450 ICC IDs; symbols: A1/A2 NOCs, QUP-core, CNOC, GEM, LPASS, LLCC (with display-specific pair), MNOC (with display-specific path), CDSP, PCIe ANOC, SNOC; deps: none; role: DT endpoint numbering for several provider instances; risk/study note: display has dedicated memory-path IDs (`*_DISP`), so generic LLCC/MNOC nodes are not always the right sink/source.
