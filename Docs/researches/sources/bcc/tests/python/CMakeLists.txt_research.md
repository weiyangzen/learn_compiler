# Research: sources/bcc/tests/python/CMakeLists.txt

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/python/CMakeLists.txt`
- Purpose: defines the Python test matrix and probes for optional external binaries.
- Important symbols/config: `find_program` for `arping`, `netperf`, `iperf/iperf3`; many `add_test(...)` entries invoke `${TEST_WRAPPER}` with modes like `sudo`, `namespace`, or `simple`.
- Integration role: the central orchestration layer for Python integration tests.
- Risks/study notes: tests are numerous, privilege-heavy, and partly architecture-gated (`usdt` skipped on ppc64/ppc64le).
