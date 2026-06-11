# Research: sources/bpf-next/drivers/hwtracing/intel_th/msu-sink.c

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/intel_th/msu-sink.c`
- Example pluggable MSU buffer backend registering a software “sink” via `module_intel_th_msu_buffer`.
- Important symbols: `struct msu_sink_private`; callbacks `assign`, `unassign`, `alloc_window`, `free_window`, `ready`; fixed `MAX_SGTS`.
- Dependencies/integration: depends on the public Linux Intel TH MSU buffer interface (`linux/intel_th.h`) and on `intel_th_msc_window_unlock()` to re-arm processed windows.
- Risks/study notes: allocation error paths do not free already allocated DMA blocks within a partially built window here, so cleanup responsibility depends on surrounding caller patterns; useful as a reference implementation for custom sinks.
