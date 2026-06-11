# Research: sources/bpf-next/arch/x86/um/os-Linux/tls.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/os-Linux/tls.c`
Purpose: Linux-host helpers for thread-area TLS via syscalls/ptrace on 32-bit style descriptors. Important symbols: `check_host_supports_tls()`, `os_set_thread_area()`, `os_get_thread_area()`. Dependencies: `__NR_get_thread_area`, ptrace thread-area requests, `user_desc_t`. Integration role: host-facing backend used by UML TLS management. Risks/study notes: host TLS GDT slot base varies between i386 and x86_64 compat mode and is probed at runtime.
