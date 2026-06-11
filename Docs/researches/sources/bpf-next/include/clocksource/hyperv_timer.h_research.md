# Research: sources/bpf-next/include/clocksource/hyperv_timer.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/clocksource/hyperv_timer.h`
Purpose: Hyper-V guest timer/clocksource interface, including the TSC page read protocol. Key symbols/config: timer limits, setup/cleanup externs under `CONFIG_HYPERV_TIMER`, and inline `hv_read_tsc_page_tsc()` implementing the sequence-checked `tsc_scale`/`tsc_offset` read with `smp_rmb()`. Dependencies/integration: depends on `hyperv/hvhdk.h`, arch `hv_get_raw_timer()`, and Hyper-V TSC page layout. Risks/study notes: a `tsc_sequence` of `0` is treated as unreliable time source; the double-sequence read protocol is mandatory to avoid torn updates.
