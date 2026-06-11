# Research: sources/bpf-next/tools/testing/selftests/bpf/urandom_read_lib2.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/urandom_read_lib2.c`
- Purpose: companion shared-library TU exposing a semaphore-less USDT probe.
- Important symbols/config: `urandlib_read_without_sema()` emits `STAP_PROBE3(urandlib, read_without_sema, ...)`.
- Dependencies/integration: linked with `urandom_read` alongside lib1 to provide contrast between semaphore and non-semaphore probes in shared objects.
- Risks/study notes: minimal control case; useful to compare against lib1 behavior.
