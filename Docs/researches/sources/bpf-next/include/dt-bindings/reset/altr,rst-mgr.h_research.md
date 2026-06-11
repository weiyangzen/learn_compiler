# Research: sources/bpf-next/include/dt-bindings/reset/altr,rst-mgr.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/altr,rst-mgr.h`
Purpose: Legacy Altera reset-manager IDs. Important symbols: CPU/L2, peripheral, DMAIF, bridge, and misc/cold resets. Dependencies: none. Integration: DTS binds reset consumers to these controller-local IDs. Risks/study: several IDs correspond to bridges or cold-reset logic rather than leaf IP blocks.
