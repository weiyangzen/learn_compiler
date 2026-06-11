# Research: sources/bpf-next/tools/testing/selftests/membarrier/membarrier_test_impl.h

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/membarrier/membarrier_test_impl.h`
Purpose: shared inline test implementation for membarrier syscall coverage.

Important symbols/configuration: `sys_membarrier()`, `registrations` accumulator, helpers for invalid command/flags, global/private expedited variants, registration queries, and `test_membarrier_query()/fail()/success()`.

Dependencies: `linux/membarrier.h`, raw syscall ABI, kselftest result/exit helpers.

Integration role: centralizes actual test logic used by both single-threaded and multi-threaded binaries.

Risks: `test_membarrier_private_expedited_sync_core_success()` uses `MEMBARRIER_CMD_PRIVATE_EXPEDITED` instead of `_SYNC_CORE`, which looks suspicious and may under-test the intended command; helper plan counts depend on queried feature bits.

Study notes: `registrations` is tracked in userspace and compared against `MEMBARRIER_CMD_GET_REGISTRATIONS`, so tests assert kernel bookkeeping explicitly.
