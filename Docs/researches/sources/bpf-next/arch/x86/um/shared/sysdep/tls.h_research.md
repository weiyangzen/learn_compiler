# Research: sources/bpf-next/arch/x86/um/shared/sysdep/tls.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/shared/sysdep/tls.h`
Purpose: declares host/user `user_desc_t` abstraction and TLS helper APIs. Important symbols: `user_desc_t`, `os_set_thread_area()`, `os_get_thread_area()`, `GDT_ENTRY_TLS_MIN_I386`, `GDT_ENTRY_TLS_MIN_X86_64`. Integration role: shared contract between host TLS backend and guest-visible TLS management. Risks/study notes: dual definition under `__UM_HOST__` avoids libc/kernel header conflicts.
