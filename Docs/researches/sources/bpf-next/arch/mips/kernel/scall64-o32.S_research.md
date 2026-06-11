# Research: sources/bpf-next/arch/mips/kernel/scall64-o32.S

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/scall64-o32.S`
Purpose: o32 compatibility syscall entry on 64-bit kernels, translating 32-bit userspace calling convention into 64-bit kernel calling convention and chaining to n32/n64 when needed.

Important symbols/configuration: `handle_sys`, `sys32_syscall`, `sys32_call_table`, `trace_a_syscall`, bad-stack and `not_o32_scall` fallthroughs.

Dependencies/integration: Uses sign-extension cleanup of 32-bit args, user-stack fetch for args 5-8, trace/seccomp helpers, and `<asm/syscall_table_o32.h>` populated with compat entries.

Risks: This is the hairiest syscall shim: mixed-width sign extension, ABI translation, indirect syscall handling, and fallback dispatch all interact. Exception-table-backed stack fetch is critical.

Study notes: Compare with `scall32-o32.S` to see the extra compatibility translation layer added by 64-bit kernels.
