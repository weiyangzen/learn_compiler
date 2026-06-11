# Research: sources/bpf-next/tools/testing/selftests/bpf/map_tests/map_in_map_batch_ops.c

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/map_tests/map_in_map_batch_ops.c`
Tests batch APIs on outer maps containing inner map IDs (`ARRAY_OF_MAPS` and `HASH_OF_MAPS`). Important helpers are `create_inner_maps()`, `create_outer_map()`, `validate_fetch_results()`, and `fetch_and_validate()`, which resolve fetched inner map IDs back to FDs and verify inner contents. Dependencies include `bpf_map_get_info_by_fd`, `bpf_map_get_fd_by_id`, and both lookup and lookup-and-delete batch APIs. Risk/study note: array-of-maps “holes” are explicitly tested because iteration can return allocated-but-empty slots differently from hash maps.
