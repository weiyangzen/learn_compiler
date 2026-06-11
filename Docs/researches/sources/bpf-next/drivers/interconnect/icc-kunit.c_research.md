# Research: sources/bpf-next/drivers/interconnect/icc-kunit.c

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/icc-kunit.c`
- Purpose: KUnit coverage for core ICC behavior: topology setup, per-path bandwidth voting, aggregation, and bulk operations.
- Important symbols/configuration: constructs a minimal provider with `icc_test_set`, `icc_test_aggregate`, `icc_test_get_bw`; `icc_test_create_path()` manually links `req_node` entries into node `req_list` because it bypasses `icc_get()`; test cases validate link topology, `icc_enable`/`icc_disable`, tag propagation, aggregation on shared bus nodes, and bulk helpers.
- Dependencies/integration: exercises exported core/bulk APIs against a synthetic platform device/provider. It includes `internal.h` to allocate `struct icc_path` directly.
- Risks/study notes: manual mock paths skip provider user-count bookkeeping and path discovery, so these tests validate aggregation semantics more than full lifecycle fidelity. `icc_test_destroy_path()` removes hlist entries directly instead of calling `icc_put()`, so it intentionally bypasses normal teardown paths.
