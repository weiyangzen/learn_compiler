# Research: sources/bpf-next/arch/parisc/kernel/ftrace.c

Source group: `group-000803-713d0744f79e`
Grouped report: `Docs/researches/groups/group-000803-713d0744f79e_research.md`

## `sources/bpf-next/arch/parisc/kernel/ftrace.c`
- Purpose: PA-RISC ftrace backend for function tracing, function-graph tracing, dynamic patching, and kprobes-on-ftrace.
- Important symbols/config: `ftrace_function_trampoline()` is the runtime hook that invokes `ftrace_func`; `prepare_ftrace_return()` rewrites the saved return pointer to `parisc_return_to_handler` when graph tracing is enabled; `ftrace_graph_enable` is a static key; dynamic ftrace uses `ftrace_make_call()` / `ftrace_make_nop()` and `ftrace_call_adjust()`.
- Dependencies: relies on PA-RISC instruction encoding details, function descriptors on `CONFIG_64BIT`, and text patching via `__patch_text()` / `__patch_text_multiple()`. It also uses core ftrace, jump labels, kprobes, and `copy_from_kernel_nofault()`.
- Integration role: translates generic tracing decisions into actual patchable instruction sequences in function prologues. The 64-bit trampoline arrays embed either direct branch-via-register sequences or alignment-specific variants depending on `rec->ip & 0x4`.
- Risks/study notes: `ftrace_modify_call()` is a stub returning `0`, so dynamic retargeting appears unsupported/unused here; trampoline patching assumes the reserved patchable area is all NOPs before modification; 64-bit alignment handling is architecture-specific and easy to break if prologue layout changes.
