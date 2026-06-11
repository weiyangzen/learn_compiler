# Research: sources/bpf-next/tools/perf/builtin-buildid-list.c

Source group: `group-004440-6b4e8d55960f`
Grouped report: `Docs/researches/groups/group-004440-6b4e8d55960f_research.md`

## `sources/bpf-next/tools/perf/builtin-buildid-list.c`
- Purpose: lists build IDs from ELF files, current kernel maps, or perf data files.
- Important symbols: `buildid__map_cb()` prints build-id plus map address range and DSO name; `buildid__show_kernel_maps()` enumerates kernel maps on a host machine; `perf_session__list_build_ids()` first tries to treat input as an ELF file, otherwise opens a perf session and optionally marks DSOs with hits before printing build IDs.
- Dependencies: build-id, DSO/map/session/symbol/data helpers, pager, zstd init for compressed data, perf header feature checks.
- Integration role: inspection/diagnostic command for understanding what binaries/modules a perf recording references.
- Risks: with AUXTRACE present, `with_hits` is forcibly disabled to avoid expensive decode, which changes semantics; output completeness may degrade if zstd init fails; command silently falls back from ELF mode to perf-data mode.
- Study notes: `with_hits` filtering is implemented by processing events only when necessary and by `dso__skip_buildid()` during DSO printing.
