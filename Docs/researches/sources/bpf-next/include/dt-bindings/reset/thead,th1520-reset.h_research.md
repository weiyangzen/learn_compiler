# Research: sources/bpf-next/include/dt-bindings/reset/thead,th1520-reset.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/reset/thead,th1520-reset.h`
TH1520 reset-binding header split by subsystem: AO, AP, DSP, MISC, VI, VO, and VP. Each block restarts numbering from zero, so the real reset-controller context must determine which namespace applies; the symbols encode both bus-side (`*_APB`, `*_AXI`) and core-side resets. Primary risk is namespace confusion: identical numeric ranges exist in multiple subsystem sections, so DTS/users must bind against the correct controller instance.
