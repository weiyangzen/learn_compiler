# Research: sources/bpf-next/tools/testing/selftests/rseq/legacy_check.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/legacy_check.c`
Purpose: validates legacy rseq ABI behavior where signal delivery updates `cpu_id_start` in the registered ABI area.

Important symbols/configuration: fixture `legacy`; `cpu_id_in_sigfn` captures the signal-observed value. `FIXTURE_SETUP` uses `__rseq_register_current_thread(true, true)` and skips if the kernel lacks rseq or glibc already owns registration.

Dependencies/integration: depends on `rseq.h`, direct access to `struct rseq_abi`, signals, and kselftest harness.

Risks: this test mutates `rs->cpu_id_start` directly, so it depends on the ABI area being writable and maintained by the kernel as expected for legacy mode. It can be skipped in glibc-managed environments.

Study notes: the interesting invariant is that both normal execution and signal context repopulate `cpu_id_start` after the test overwrites it with `-1`.
