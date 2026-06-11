# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/read_vsyscall.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/read_vsyscall.c`
- Purpose: verifies helper return codes when reading the x86-64 vsyscall page through various kernel/user read helpers.
- Key symbols/config: guarded by `__x86_64__`; `all_read[]` maps helper names to expected errors (`-ERANGE` or `-EFAULT`); test sets `skel->bss->user_ptr = VSYSCALL_ADDR`, triggers once, and checks the returned code array.
- Dependencies/integration: `read_vsyscall.skel.h`, `asm/vsyscall.h`, BPF-side helper dispatch/result collection.
- Risks/study notes: skips on non-x86; intentionally notes that userspace may not map vsyscall, but error-code expectations remain stable.
