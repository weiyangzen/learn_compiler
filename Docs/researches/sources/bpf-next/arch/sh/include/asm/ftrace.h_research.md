# Research: sources/bpf-next/arch/sh/include/asm/ftrace.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/ftrace.h`
- Purpose/key symbols: SH function-tracing ABI: instruction size constants, `mcount` address math, dynamic-ftrace call-site offsets, `dyn_arch_ftrace`, return hook prep, and NMI enter/exit hooks.
- Dependencies/integration/risks: Conditioned on `CONFIG_FUNCTION_TRACER` and `CONFIG_DYNAMIC_FTRACE`; integrates with architecture ftrace trampolines and `return_address()`. Risk is binary patching sensitivity: the offset macros assume fixed call stub distances.
