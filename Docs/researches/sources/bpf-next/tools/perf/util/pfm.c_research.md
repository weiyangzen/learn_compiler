# Research: sources/bpf-next/tools/perf/util/pfm.c

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/pfm.c`
- Purpose: optional libpfm4 integration for parsing libpfm event strings and listing supported libpfm events as perf events.
- Important symbols: `parse_libpfm_events_option`, `print_libpfm_events`, `is_libpfm_event_supported`, `print_libpfm_event`, `libpfm_initialize`.
- Dependencies/integration: depends on libpfm’s encoding and enumeration APIs, then reuses perf’s `evsel`/`evlist` machinery to add/open events and print them through `print_callbacks`.
- Risks/study notes: support is determined by actual event open on the host, not just libpfm metadata; group parsing is simple and rejects nested groups; init failures only warn.
