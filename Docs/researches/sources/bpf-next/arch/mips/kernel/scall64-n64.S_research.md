# Research: sources/bpf-next/arch/mips/kernel/scall64-n64.S

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/scall64-n64.S`
Purpose: Native 64-bit syscall entry/dispatch path for n64 ABI.

Important symbols/configuration: `handle_sys64`, `sys_call_table`, tracing branch `syscall_trace_entry`, illegal-syscall handling.

Dependencies/integration: Uses `__NR_64_Linux` numbering, generic tracing/seccomp/audit helpers, and the generated `<asm/syscall_table_n64.h>` table.

Risks: ABI correctness is concentrated in saved-register/result conventions and in coexistence with compat entry stubs when enabled.

Study notes: This is the cleanest syscall path in the set: all args already in 64-bit argument registers, direct indexed dispatch.
