# Research: sources/bpf-next/arch/x86/kernel/ftrace.c

Source group: `group-000929-69dbe7f76765`
Grouped report: `Docs/researches/groups/group-000929-69dbe7f76765_research.md`

## `sources/bpf-next/arch/x86/kernel/ftrace.c`
- Purpose: x86 dynamic ftrace text patching, trampoline allocation/update, and function-graph hookup for both normal and regs-saving callsites.
- Important symbols: `ftrace_arch_code_modify_prepare()/post_process()`, `ftrace_make_nop()`, `ftrace_make_call()`, `ftrace_replace_code()`, `ftrace_update_ftrace_func()`, trampoline helpers (`create_trampoline()`, `arch_ftrace_update_trampoline()`, `arch_ftrace_trampoline_func()`), and graph hooks `prepare_ftrace_return()` / `ftrace_graph_func()`.
- Text patching model: verifies existing bytes with `ftrace_verify_code()`, then patches with `text_poke_early()`, `smp_text_poke_batch_add()`, or `smp_text_poke_single()`. `text_mutex` protects against module/livepatch permission races.
- 64-bit dynamic trampolines: clones template code from assembly stubs, rewrites the embedded `function_trace_op` RIP-relative load to point at per-trampoline `ops`, patches the callback call target, and flips permissions with `execmem_alloc_rw()` plus `set_memory_rox()/set_memory_ro()`.
- Function-graph integration: for non-`WITH_ARGS`, patches `ftrace_graph_call`; generic graph return handling uses `prepare_ftrace_return()` and `return_to_handler` assembly glue.
- Dependencies/integration: tightly coupled to `ftrace_32.S`/`ftrace_64.S` layout markers (`ftrace_caller_end`, `ftrace_call`, op-pointer labels, etc.), text patching APIs, retpoline/SLS mitigations, and function graph core.
- Risks/study notes: assembly/C offsets must stay in sync; copied trampoline regions are layout-sensitive; incorrect opcode expectations trigger WARNs and can break live code patching.
