# Research: sources/bpf-next/tools/include/uapi/linux/kcmp.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/kcmp.h`
Purpose: UAPI for `kcmp()` object-comparison types. Important symbols are `enum kcmp_type` and `struct kcmp_epoll_slot`; dependency is `linux/types.h`. Integration role: a small ABI descriptor used when comparing process resources such as files, VM, signal handlers, or epoll targets. Risks/study notes: semantics of comparison results are not in this file, so consumers need syscall-level knowledge elsewhere; this header only supplies type and payload encoding.
