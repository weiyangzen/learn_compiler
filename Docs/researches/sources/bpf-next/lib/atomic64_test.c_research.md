# Research: sources/bpf-next/lib/atomic64_test.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/atomic64_test.c`
- Purpose: kernel module self-test covering `atomic_t` and `atomic64_t` operation families, including acquire/release/relaxed variants.
- Important symbols: macro suite `TEST`, `FAMILY_TEST`, `RETURN_FAMILY_TEST`, `FETCH_FAMILY_TEST`, `TEST_ARGS`; test bodies `test_atomic()` and `test_atomic64()`; module init/exit hooks.
- Dependencies/config: uses `BUG_ON`, `WARN`, `module_init`, `module_exit`; `CONFIG_X86` path prints CX8/SSE capability context via `boot_cpu_has()`.
- Integration role: regression test for generic and arch atomic implementations, validating both value updates and return semantics.
- Risks: module aborts on failures via `BUG_ON`; coverage is functional, not concurrency stress or memory-order litmus testing.
- Study notes: good map of supported atomic API surface, especially the naming convention for `_acquire`, `_release`, `_relaxed`, `fetch_*`, `*_return`, and special cases like `inc_not_zero`.
