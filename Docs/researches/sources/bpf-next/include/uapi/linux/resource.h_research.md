# Research: sources/bpf-next/include/uapi/linux/resource.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/resource.h`
- Purpose/integration: userspace resource accounting/limits ABI: `rusage`, `rlimit`, priorities, and inclusion of arch-specific resource numbers.
- Key symbols/deps: depends on `linux/time_types.h`, `linux/types.h`, and `asm/resource.h`; defines `RUSAGE_*`, `struct rusage`, `struct rlimit`, `struct rlimit64`, `RLIM64_INFINITY`, priority classes, `_STK_LIM`, and `MLOCK_LIMIT`.
- Risks/study notes: actual `RLIMIT_*` numbers come from the arch include; `struct rusage` still uses old timeval-based fields, preserving longstanding ABI rather than modern timespec forms.
