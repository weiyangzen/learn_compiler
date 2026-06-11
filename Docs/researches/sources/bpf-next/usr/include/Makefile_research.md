# Research: sources/bpf-next/usr/include/Makefile

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/usr/include/Makefile`
Build rules for exported UAPI header self-tests. Important configuration includes the large `no-header-test*` and `uses-libc` blacklists, `hdrtest-flags`, the double-include guard check, optional C++ compilation, and invocation of `headers_check.pl`. Integration role: enforce that exported headers are standalone and userspace-safe.
