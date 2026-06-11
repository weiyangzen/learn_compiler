# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_map_in_map_invalid.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_map_in_map_invalid.c`
Intentional invalid map definition: an `ARRAY_OF_MAPS` with `max_entries = 0`. The attached XDP program is a no-op; failure is expected at map creation, not at verification time. This is purely loader/map-definition validation.
