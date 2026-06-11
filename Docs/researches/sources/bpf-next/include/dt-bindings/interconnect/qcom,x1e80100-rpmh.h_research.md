# Research: sources/bpf-next/include/dt-bindings/interconnect/qcom,x1e80100-rpmh.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,x1e80100-rpmh.h`
Purpose: RPMh interconnect IDs for the X1E80100 platform, with broader client-PC style topology. Important groups include DDR perf mode, multiple PCIe north/south fabrics, USB aggregate fabrics, LPASS paths, and many PCIe/USB endpoints. No includes; used by Qualcomm/X1E DTs plus ICC drivers. Risks/study notes: this file has the densest topology split in the set, so local numbering, north/south fabric distinctions, and USB aggregate vs endpoint nodes are the main review points.
