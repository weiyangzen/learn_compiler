# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/probe_user.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/probe_user.c`
- Purpose: checks user-memory probe read/write from kprobes on `connect`-related syscalls, including architecture-specific variants.
- Key symbols/config: program set includes `handle_sys_connect` and `handle_sys_socketcall` on s390x; initializes `test_pro.bss` with `test_pid`, attaches found programs, performs a real `connect()`, then verifies saved original sockaddr and modified current sockaddr.
- Dependencies/integration: raw object loading from `test_probe_user.bpf.o`, BSS map initialization via `bpf_map__set_initial_value()`, kprobe attach, socket syscalls.
- Risks/study notes: architecture and syscall ABI sensitive; the BSS struct layout in userspace must match the BPF-side `.bss` definition exactly.
