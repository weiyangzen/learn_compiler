# Research: sources/bpf-next/arch/mips/kernel/ftrace.c

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/ftrace.c`
Purpose: MIPS backend for dynamic ftrace, function-graph tracing, and syscall address lookup.

Key symbols/configuration: `CONFIG_DYNAMIC_FTRACE` enables runtime patching via `ftrace_modify_code*()`, `ftrace_make_nop()`, `ftrace_make_call()`, `ftrace_update_ftrace_func()`, `ftrace_dyn_arch_init()`. `CONFIG_FUNCTION_GRAPH_TRACER` adds graph caller patching and `prepare_ftrace_return()`. `CONFIG_FTRACE_SYSCALLS` adds `arch_syscall_addr()` for O32/N32/64 ABIs.

Dependencies/integration: depends on MIPS instruction encoding rules (`jal`, compat-space checks, delay slots), cache flush helpers, `safe_store_code`/`safe_load_code`, and the assembly entrypoints in `mcount.S`. Module vs core kernel callsites are handled differently because modules may need long-call sequences.

Risks/study notes: runtime text patching is correctness-critical; 32-bit paths patch paired instructions and remove legacy stack-adjust delay slots. Function-graph return-address discovery has GCC-version and ABI-specific logic, especially without `KBUILD_MCOUNT_RA_ADDRESS`.
