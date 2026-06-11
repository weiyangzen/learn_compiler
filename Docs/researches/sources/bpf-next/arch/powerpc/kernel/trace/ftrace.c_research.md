# Research: sources/bpf-next/arch/powerpc/kernel/trace/ftrace.c

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/trace/ftrace.c`
- Purpose: modern PowerPC ftrace text patching path, especially for patchable function entry and out-of-line stubs.
- Important symbols/config: `ftrace_call_adjust()`, `ftrace_get_call_inst()`, `ftrace_init_ool_stub()`, `ftrace_replace_code()`, `ftrace_init_nop()`, `ftrace_dyn_arch_init()`, and graph hook `ftrace_graph_func()`. Key configs are `CONFIG_ARCH_USING_PATCHABLE_FUNCTION_ENTRY`, `CONFIG_PPC_FTRACE_OUT_OF_LINE`, `CONFIG_DYNAMIC_FTRACE_WITH_CALL_OPS`, `...WITH_REGS`, `...WITH_DIRECT_CALLS`, and `CONFIG_MODULES`.
- Integration/risk/study notes: depends on `asm/text-patching.h`, instruction decoders, module trampolines, reserved `.tramp.ftrace.*` areas, and assembly entry stubs. Main risk is instruction-sequence drift: several paths assume exact emitted NOP/`mflr`/branch patterns and module/global-entry quirks, including a Clang PPC64 workaround.
