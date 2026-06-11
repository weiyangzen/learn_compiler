# Research: sources/bpf-next/tools/testing/selftests/cgroup/Makefile

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/cgroup/Makefile`
- Purpose: build and test manifest for the cgroup selftest suite plus shared library wiring.
- Important symbols: enumerates shell tests, generated helpers, and C binaries; includes `lib/libcgroup.mk` so most binaries link against shared cgroup utility objects.
- Dependencies: `../lib.mk`, `lib/libcgroup.mk`, local headers from `clone3` and `pidfd`.
- Integration role: central aggregator for v2 core/controller tests and a few v1 shell scripts.
- Risks: many tests are root- and environment-dependent; omission from `TEST_GEN_PROGS` means a source file is not exercised by default.
- Study notes: this directory is organized around controller families, with `libcgroup` providing the reusable execution and file helpers.
