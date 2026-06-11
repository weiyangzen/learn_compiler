# Research: sources/bpf-next/tools/testing/selftests/bpf/test_maps.h

Source group: `group-004604-fe46319b0964`
Grouped report: `Docs/researches/groups/group-004604-fe46319b0964_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_maps.h`
- Purpose: tiny shared header for map selftests.
- Important symbols/config:
  - `CHECK(...)` prints `__func__`, `__LINE__`, a tag, then `exit(-1)` on failure.
  - Declares global `skips`.
  - Defines `retry_for_error_fn` and exports `map_update_retriable(...)`.
- Dependencies: standard C headers only; consumed by `test_maps.c`.
- Integration role: provides a lightweight failure/reporting contract distinct from the richer `test_progs.h` harness macros.
- Risks:
  - `CHECK` terminates the process immediately, so callers cannot accumulate failures.
  - Macro returns no value on success, so it is only suitable for statement-expression style use.
- Study notes: this header is intentionally minimal because `test_maps.c` mostly uses raw `assert()` and libbpf syscalls directly.
