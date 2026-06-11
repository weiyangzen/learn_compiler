# Research: sources/bpf-next/tools/testing/selftests/damon/Makefile

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/damon/Makefile`
Purpose: manifest for DAMON selftests, including small C generators, Python helpers, shell scripts, and regression reproducers. Important configuration: `TEST_GEN_FILES += access_memory access_memory_even`, `TEST_FILES` for `_damon_sysfs.py`, `drgn_dump_damon_status.py`, `_common.sh`, and `TEST_PROGS` listing functional plus regression tests. Dependencies: shared `lib.mk`, Python, shell, optionally drgn. Integration role: packages a mixed-language test suite around DAMON sysfs and runtime behavior. Risks: several runtime dependencies are external tools rather than build-time-linked libraries. Study notes: the division between generated helper binaries and executable tests is important for the Python scripts that spawn those binaries.
