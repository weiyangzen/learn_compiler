# Research: sources/bpf-next/arch/x86/um/tls_32.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/tls_32.c`
Purpose: full 32-bit UML TLS descriptor management, including host capability detection, deferred flushing, syscall handlers, and ptrace helpers. Important symbols: `host_supports_tls`, `host_gdt_entry_tls_min`, `do_set_thread_area()`, `load_TLS()`, `arch_switch_tls()`, `arch_set_tls()`, `SYSCALL_DEFINE1(set_thread_area)`, `SYSCALL_DEFINE1(get_thread_area)`, `ptrace_{get,set}_thread_area()`, `__setup_host_supports_tls()`. Dependencies: host TLS backend, seccomp stub shared data, `LDT_empty()`, thread arch TLS array. Integration role: emulates x86 TLS semantics on top of host thread areas for 32-bit UML guests. Risks/study notes: deferred syncing in seccomp mode is subtle; host GDT slot range is runtime-detected; kernel threads skip TLS switching.
