# Research: sources/bpf-next/arch/mips/include/asm/ftrace.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/ftrace.h`
- Purpose: MIPS ftrace support, including mcount symbol definitions, safe instruction/data patch helpers, and syscall-symbol matching quirks.
- Important symbols/config: `MCOUNT_ADDR`, `safe_load/safe_store` with fixup/ex-table sections, `prepare_ftrace_return`, empty `dyn_arch_ftrace`, and `arch_syscall_match_sym_name()` for `__sys_` aliases.
- Dependencies/integration/risk: gated by `CONFIG_FUNCTION_TRACER`, `CONFIG_DYNAMIC_FTRACE`, `CONFIG_FTRACE_SYSCALLS`; relies on `PTR_WD`, exception tables, and inline asm patchability. Risk is patch safety and architecture-specific symbol naming.
