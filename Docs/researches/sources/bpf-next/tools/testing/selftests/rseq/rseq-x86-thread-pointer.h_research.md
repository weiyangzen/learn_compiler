# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-x86-thread-pointer.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-x86-thread-pointer.h`
- Purpose: x86 thread-pointer accessor using GCC builtin on new compilers, else explicit `%fs:0`/`%gs:0`.
- Important symbols: `rseq_thread_pointer()`, guarded by `__GNUC_PREREQ(11, 1)`.
- Dependencies/integration: selected by `rseq-thread-pointer.h` for x86 targets.
- Risks: older compiler fallback is segment-register specific and assumes standard TLS setup.
- Study notes: the fallback path explains how the rest of the x86 backend can use TP-relative offsets without libc help.
