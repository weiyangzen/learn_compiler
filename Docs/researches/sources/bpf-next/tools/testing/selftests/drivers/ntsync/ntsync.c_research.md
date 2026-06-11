# Research: sources/bpf-next/tools/testing/selftests/drivers/ntsync/ntsync.c

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/ntsync/ntsync.c`
Purpose: extensive kselftest-harness coverage for the `ntsync` driver’s semaphore, mutex, event, wait-any/all, alertable waits, wakeups, and stress behavior. Important symbols: helper wrappers around `NTSYNC_IOC_*` ioctls (`read_sem_state`, `unlock_mutex`, `wait_any`, `wait_all`, alert variants); many `TEST()` cases validate state transitions and errno semantics; threaded helpers (`wait_thread`, `wait_for_thread`) verify blocking wakeups; `stress_wait` contends on a shared mutex with multiple threads. Dependencies: `/dev/ntsync`, `<linux/ntsync.h>`, pthreads, `kselftest_harness.h`. Integration role: executable ABI/UAPI contract test for a synchronization primitive driver. Risks/study notes: tests rely on exact errno behavior like `EOWNERDEAD`, `ETIMEDOUT`, `EINVAL`; resource lifetime and close-while-waiting semantics are a major focus.
