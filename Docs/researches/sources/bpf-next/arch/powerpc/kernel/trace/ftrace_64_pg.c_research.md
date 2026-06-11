# Research: sources/bpf-next/arch/powerpc/kernel/trace/ftrace_64_pg.c

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/trace/ftrace_64_pg.c`
- Purpose: older/classic PPC64 ftrace implementation for non-patchable-entry kernels, including branch trampolines and module call rewriting.
- Important symbols/config: `ftrace_make_nop()`, `ftrace_make_call()`, `ftrace_modify_call()`, `setup_mcount_compiler_tramp()`, `find_ftrace_tramp()`, `ftrace_dyn_arch_init()`, and function-graph helpers. It distinguishes in-range REL24 branches from out-of-range trampoline cases.
- Integration/risk/study notes: tightly coupled to compiler-generated `_mcount` long-branch stubs, module arch trampolines, and entry assembly in `ftrace_64_pg_entry.S`. Fragility comes from validating live opcodes and ABI-specific TOC restore sequences; wrong expectations lead to patch refusal rather than silent corruption.
