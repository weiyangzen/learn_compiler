# Research: sources/bpf-next/arch/arm/kernel/unwind.c

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/kernel/unwind.c`
Implements ARM EABI unwind-table based stack unwinding for core kernel and modules. Core logic is `search_index()`, `unwind_find_origin()`, `unwind_find_idx()`, unwind bytecode decoding/execution (`unwind_get_byte()`, `unwind_exec_insn()` and helpers), `unwind_frame()`, `unwind_backtrace()`, plus module table registration via `unwind_table_add()/del()`; dummy `__aeabi_unwind_cpp_pr*` symbols satisfy linker/runtime needs. Dependencies are linker-provided `__start/__stop_unwind_idx`, module text bounds, `call_with_stack` special-casing, and raw-spinlock protected unwind table lists; risks are malformed unwind metadata causing failure, support limited to personality routines 0/1 encodings handled here, and subtle stack-bound enforcement to avoid unwinding off-stack.
