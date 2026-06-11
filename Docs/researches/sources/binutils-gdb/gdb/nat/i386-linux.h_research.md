# Research: sources/binutils-gdb/gdb/nat/i386-linux.h

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/i386-linux.h`
- Purpose: declares i386-native Linux TLS and FPXREGS capability constants/state.
- Important symbols/configuration: extern `tribool have_ptrace_getfpxregs`; `static inline constexpr int i386_initial_tls_gdt = 6`.
- Dependencies/integration: comments distinguish true i386 kernels from amd64 kernels running 32-bit inferiors, which use a different TLS GDT base.
- Risks/study notes: code that assumes the host/kernel flavor from the inferior ISA alone will get the TLS slot constant wrong.
