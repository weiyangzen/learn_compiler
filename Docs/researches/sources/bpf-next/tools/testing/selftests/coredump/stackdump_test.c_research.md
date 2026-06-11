# Research: sources/bpf-next/tools/testing/selftests/coredump/stackdump_test.c

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/coredump/stackdump_test.c`
Purpose: verifies pipe-to-userspace `core_pattern` handling with a `stackdump` helper script that records stack pointers from all threads of a crashing process. Important symbols: `STACKDUMP_FILE`, `STACKDUMP_SCRIPT`, fixture setup/teardown mirroring other coredump tests, and `TEST_F_TIMEOUT(coredump, stackdump, 120)`. Dependencies: `coredump_test.h`, `../filesystems/wrappers.h`, pidfd header, writable `core_pattern`, the external `stackdump` script, and a working crash path that produces `WCOREDUMP`. Integration role: validates end-to-end integration between kernel coredump piping and a userspace analyzer script rather than socket transport. Risks: uses `dirname()` on the `readlink("/proc/self/exe")` buffer in-place; waits up to 10 seconds for output file appearance; assumes exactly `1 + NUM_THREAD_SPAWN` lines are emitted. Study notes: the assertion is intentionally simple: all captured stack pointer values must be nonzero, not semantically decoded.
