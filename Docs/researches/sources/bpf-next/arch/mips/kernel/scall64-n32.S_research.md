# Research: sources/bpf-next/arch/mips/kernel/scall64-n32.S

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/scall64-n32.S`
Purpose: n32 compatibility syscall dispatch for 64-bit kernels, with fallback to n64 handling.

Important symbols/configuration: `handle_sysn32`, `sysn32_call_table`, `n32_syscall_trace_entry`, `not_n32_scall`.

Dependencies/integration: Shares entry frame format and tracing helpers with other syscall stubs; checks `__NR_N32_Linux` range and dispatches through `<asm/syscall_table_n32.h>`.

Risks: Correct chaining to `handle_sys64` when number is not n32 is essential; mixed-ABI builds depend on conditional save/entry prologue logic.

Study notes: Much simpler than o32 because n32 keeps more register-based argument passing and avoids user-stack argument copying.
