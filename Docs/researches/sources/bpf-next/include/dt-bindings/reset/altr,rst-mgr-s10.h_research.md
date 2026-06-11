# Research: sources/bpf-next/include/dt-bindings/reset/altr,rst-mgr-s10.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/altr,rst-mgr-s10.h`
Purpose: Stratix10 reset-manager IDs. Important symbols: grouped CPU, peripheral, bridge, cold, debug, and TAP resets with block-based numbering. Dependencies: none. Integration: DTS reset consumers use these IDs on the S10 reset manager. Risks/study: same flattened register/bit model as Arria10, but with more cores and newer peripherals like I3C.
