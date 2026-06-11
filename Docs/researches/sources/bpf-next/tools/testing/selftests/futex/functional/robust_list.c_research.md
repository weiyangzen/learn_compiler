# Research: sources/bpf-next/tools/testing/selftests/futex/functional/robust_list.c

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/futex/functional/robust_list.c`
Purpose: tests robust futex list syscalls and kernel exit-time cleanup semantics, including `list_op_pending`, multi-element lists, and malformed circular lists.

Important symbols/configuration: wrappers for `set_robust_list`/`get_robust_list`; `struct lock_struct` embeds futex word plus robust-list node; `mutex_lock()` is a minimal robust-lock implementation; clone-based child helpers simulate dying while holding locks; tests cover self/child list retrieval and waking waiters with `FUTEX_OWNER_DIED`.

Dependencies: `futextest.h`, kselftest harness, clone/mmap barriers, robust futex UAPI.

Integration role: rare but important ABI coverage for userspace-managed robust mutex metadata.

Risks: custom mutex implementation is intentionally incomplete and only suitable for test scenarios. Some waits use `wait()` instead of `waitpid()` and can be sensitive if additional children exist.

Study notes: this is one of the richer educational files in the subset because it shows how robust lists are meant to be wired up in userspace.
