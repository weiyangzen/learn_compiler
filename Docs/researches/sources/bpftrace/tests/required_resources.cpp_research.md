# Research: sources/bpftrace/tests/required_resources.cpp

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/required_resources.cpp`
Purpose: round-trip tests for binary serialization of `RequiredResources`. Important symbols: `save_state()`/`load_state()` coverage includes probe IDs, `system_args` field metadata with `Bitfield`, `maps_info` with `LinearHistogramArgs`, serialized `Probe` objects, and multiple independent members. Dependencies/integration: depends on `FormatString`, `Field`, `SizedType` factories like `CreateInt32()`/`CreateInet()`, and `ProbeType`. Risks/study notes: this is effectively persistence-format coverage; changing serialized layout or variant ordering can silently break compatibility if not kept in sync.
