# Research: sources/bpf-next/tools/perf/tests/shell/jitdump-python.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/jitdump-python.sh`
- Purpose: end-to-end test of Python perf JIT dump support.
- Important symbols/config: sources `setup_python.sh`, checks `python -Xperf_jit` availability, records a tiny Python call stack (`foo`/`bar`/`baz`), runs `perf inject -j`, adds generated `/tmp/jitted-*.so` files to the build-id cache, and verifies symbolized report output.
- Dependencies/integration: depends on Python support for `-Xperf_jit`, dwarf callchains, perf inject JIT processing, and build-id cache operations.
- Risks/study notes: very feature/version dependent; temp-file conventions under `/tmp` are part of the contract.
