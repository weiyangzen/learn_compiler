# Research: sources/binutils-gdb/gdb/nat/amd64-linux.h

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/amd64-linux.h`
- Purpose: supplies the amd64-hosted `-m32` Linux TLS GDT base constant.
- Important symbols/configuration: `static inline constexpr int i386_initial_tls_gdt = 12`.
- Dependencies/integration: explicitly documents that this is the amd64-host version of the constant described in `nat/i386-linux.h`.
- Risks/study notes: this constant is ABI/kernel-behavior knowledge; confusing it with the true i386 value (`6`) would break thread-area ptrace operations for 32-bit inferiors on amd64 kernels.
