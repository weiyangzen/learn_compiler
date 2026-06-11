# Research: sources/bpf-next/arch/s390/kernel/mcount.S

Source group: `group-000868-343971c70d63`
Grouped report: `Docs/researches/groups/group-000868-343971c70d63_research.md`

## `sources/bpf-next/arch/s390/kernel/mcount.S`
Purpose: s390 assembly trampolines for function tracing, function-graph tracing, hotpatch trampolines, and rethook return interception.

Important symbols/configuration: `ftrace_caller`, `ftrace_regs_caller`, `ftrace_common`, `return_to_handler`, shared hotpatch trampolines `ftrace_shared_hotpatch_trampoline_br` and optional `_exrl`, and `arch_rethook_trampoline`; stack layout macros derive from generated offsets (`__PT_*`, `__FTRACE_REGS_*`).

Dependencies: ftrace ABI, kprobes text section placement, expoline support, branch-thunk macros, PSW extraction with `epsw`/`risbg`, tracing callbacks in C (`ftrace_func`, `ftrace_return_to_handler`, `arch_rethook_trampoline_callback`).

Integration role: instrumented function prologues branch here; provides saved register frames expected by tracing core and return-graph logic; hotpatch trampolines support module/core ftrace patching.

Risks: tightly coupled to exact pt_regs/ftrace_regs layout and calling convention; several paths preserve condition codes or PSW state deliberately, so even small instruction changes are risky.

Study notes: start with `ftrace_regs_entry` macro expansion, then `ftrace_common`; the file is mostly ABI glue between compiler-inserted callsites and tracing core.
