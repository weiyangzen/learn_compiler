# Research: sources/bpf-next/include/linux/mux/consumer.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/mux/consumer.h`
- Purpose: consumer-side API for selecting and releasing multiplexer states.
- Important symbols: `mux_control_select*_delay`, `mux_state_select*_delay`, try-select variants, `mux_control_deselect`, `mux_control_get/put`, and devm getters.
- Dependencies/integration: gated by `CONFIG_MULTIPLEXER`; forward-declares `struct mux_control` and `struct mux_state` so clients can consume the API without driver internals.
- Risks/study notes: disabled-config stubs return `-EOPNOTSUPP`, `ERR_PTR(-EOPNOTSUPP)`, or `NULL` depending on “required vs optional” semantics; callers must handle all three patterns correctly.
