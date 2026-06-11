# Research: sources/bpf-next/include/dt-bindings/mux/mux.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/mux/mux.h`
Purpose: common idle-state constants for multiplexer bindings. Important symbols: `MUX_IDLE_AS_IS` and `MUX_IDLE_DISCONNECT`, both negative sentinel values. Dependencies/integration: shared by generic mux controller DT bindings where idle behavior is configurable. Risks/study notes: negative constants are deliberate sentinels, so consumers must treat them as special states rather than channel indices.
