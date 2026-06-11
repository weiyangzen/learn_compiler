# Research: sources/binutils-gdb/gdb/nat/gdb_ptrace.h

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/gdb_ptrace.h`
- Purpose: portability shim around ptrace headers, request constants, and calling conventions across BSD/System V/Linux/HP-UX variants.
- Important symbols/configuration: fallback `PT_*` request numbers, `PT_ATTACH`/`PT_DETACH`/`PT_SYSCALL`, and the `ptrace` macro wrapper that normalizes 4-arg vs 5-arg ABIs and optional `ptrace64`.
- Dependencies/integration: conditionally includes `<ptrace.h>` or `<sys/ptrace.h>`; relies on `PTRACE_TYPE_ARG*` macros from system headers or later headers.
- Risks/study notes: this file rewrites `ptrace` as a macro, so include order and ABI typedefs matter. Wrong fallback values or argument types would cause silent ptrace misbehavior.
