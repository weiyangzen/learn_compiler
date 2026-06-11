# Research: sources/bpftrace/tests/runtime/engine/cmake_vars.py

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/runtime/engine/cmake_vars.py`
Purpose: CMake-substituted feature bridge for the Python runner. Important symbol: `LIBBCC_BPF_CONTAINS_RUNTIME = bool(@LIBBCC_BPF_CONTAINS_RUNTIME@)`. Dependencies/integration: imported by `runner.py` to expose `aot` capability. Risks/study notes: Python `bool()` on substituted literals only works if CMake emits a Python-valid falsy/truthy token the generator expects.
