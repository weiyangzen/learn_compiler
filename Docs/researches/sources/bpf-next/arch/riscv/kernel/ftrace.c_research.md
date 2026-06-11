# Research: sources/bpf-next/arch/riscv/kernel/ftrace.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/ftrace.c`
- Purpose: RISC-V dynamic ftrace backend for patching callsites, handling direct calls, function graph tracer integration, and call-ops mode.
- Important symbols: `ftrace_arch_code_modify_prepare/post_process`, `__ftrace_modify_call()`, `ftrace_make_call()`, `ftrace_make_nop()`, `ftrace_init_nop()`, `ftrace_update_ftrace_func()`, `prepare_ftrace_return()`.
- Dependencies: text patching, instruction encoders (`to_auipc_t0`, `to_jalr_t0`), icache flushing, stop-machine/generic ftrace core.
- Integration role: translates generic ftrace enable/disable/update requests into RISC-V instruction patching.
- Risks: patch validation checks only the expected AUIPC in some paths; long-range targets fall back to `FTRACE_ADDR`. Ordering of `ftrace_call_dest` update relies on `smp_wmb()` plus IPI sync.
- Study notes: callsite PC math differs when `CONFIG_DYNAMIC_FTRACE_WITH_CALL_OPS` is enabled because literal ops pointers sit before the entry instructions.
