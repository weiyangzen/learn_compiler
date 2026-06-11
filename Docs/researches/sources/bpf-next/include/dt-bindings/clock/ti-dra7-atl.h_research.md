# Research: sources/bpf-next/include/dt-bindings/clock/ti-dra7-atl.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/clock/ti-dra7-atl.h`
Purpose: tiny binding header for DRA7 ATL (Audio Tracking Logic) word-select source IDs. Important symbols are `DRA7_ATL_WS_*` enumerators for various McASP frame sync signals and external reference clocks/oscillator. Dependencies/integration: DT properties selecting ATL source inputs use these constants, and ATL driver code maps them to hardware mux choices. Risks/study notes: simple ordinal ABI with no helper macros; naming implies directionality (`FSR`, `FSX`, `AHCLKX`) matters and should be preserved exactly.
