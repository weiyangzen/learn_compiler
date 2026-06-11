# Research: sources/bpf-next/arch/parisc/include/asm/ftrace.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/ftrace.h`
Declares PA ftrace integration points: `mcount`, `ftrace_function_trampoline`, `ftrace_caller`, `MCOUNT_INSN_SIZE`, and dynamic-ftrace hooks. It ties directly to the Makefile’s patchable-function-entry settings; instruction-size and caller-adjustment correctness are the main binary risks.
