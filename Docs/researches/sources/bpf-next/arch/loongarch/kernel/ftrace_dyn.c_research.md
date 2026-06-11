# Research: sources/bpf-next/arch/loongarch/kernel/ftrace_dyn.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/ftrace_dyn.c`
Purpose: dynamic ftrace text patching, graph tracing, and ftrace-backed kprobes for LoongArch. Important symbols include `ftrace_modify_code`, `ftrace_find_callable_addr`, `ftrace_make_call`, `ftrace_make_nop`, `ftrace_update_ftrace_func`, `prepare_ftrace_return`, graph-caller toggles, and `kprobe_ftrace_handler`; module builds may route through PLT entries when `bl` range is exceeded. Dependencies include `larch_insn_*` codegen/patch helpers, module arch trampolines, dynamic ftrace config options, and kprobe/perf recursion helpers. Integration role: runtime instrumentation backend for compiler-inserted patchable function entries and function-graph interception, including direct handling of module reachability constraints. Risks/study notes: branch range handling is central, with fallback to `FTRACE_REGS_ADDR` or per-module PLTs; patch validation compares current instruction against expected old encoding, so stale records or concurrent text changes fail with `-EINVAL/-EPERM`.
