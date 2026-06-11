# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_obj_id.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_obj_id.c`
Tiny raw tracepoint program that looks up an element in `test_map_id` and sinks the pointer. This is used by the harness for object ID / lifetime queries rather than by any runtime logic. The important point is just that the map is referenced by a loaded program.
