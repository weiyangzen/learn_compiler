# Research: sources/bpf-next/tools/testing/selftests/proc/thread-self.c

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/proc/thread-self.c`
- Purpose: verifies `/proc/thread-self` resolves to `<tgid>/task/<tid>` for both the main thread and a cloned thread.
- Important symbols: worker `f()` builds expected path from raw `sys_getpid/sys_gettid`; main uses `clone(CLONE_THREAD|CLONE_SIGHAND|CLONE_VM)` with mmap’d stack.
- Dependencies/integration: depends on procfs thread-self symlink semantics and Linux threading clone flags.
- Risks/study notes: main thread pauses forever after spawning the side thread; the side thread exits the process via `exit(0)`, which is how the test terminates.
