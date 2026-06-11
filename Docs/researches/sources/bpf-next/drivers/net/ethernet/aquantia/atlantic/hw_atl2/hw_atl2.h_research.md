# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2.h

Source group: `group-002394-7bc895729dee`
Grouped report: `Docs/researches/groups/group-002394-7bc895729dee_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2.h`
Purpose/symbols: Thin public header exporting ATL2 capability tables and `hw_atl2_ops`.
Dependencies/integration: Included by probe/selection code that needs chip capability descriptors and the hardware-ops vtable.
Risks/study notes: Minimal ABI surface; the important detail is that device selection is table-driven rather than hardcoded in the `.c` file alone.
