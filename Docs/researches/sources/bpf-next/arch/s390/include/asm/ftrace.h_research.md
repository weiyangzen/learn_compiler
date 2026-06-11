# Research: sources/bpf-next/arch/s390/include/asm/ftrace.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/ftrace.h`
s390 ftrace arch contract: defines `MCOUNT_INSN_SIZE=6`, `FTRACE_ADDR`, `ARCH_SUPPORTS_FTRACE_OPS`, call-site NOP generation, and register helpers for `struct ftrace_regs`. Key inline pieces are `return_address()`, `arch_ftrace_get_regs()`, IP/frame/return-address accessors, optional `arch_ftrace_set_direct_caller()` under `CONFIG_DYNAMIC_FTRACE_WITH_DIRECT_CALLS`, and syscall symbol matching that strips `__s390x_` prefixes. Integration is with stack layout (`struct stack_frame`), `pt_regs`, module hotpatch trampolines, and assembly-side `FTRACE_GEN_NOP_ASM`; risk points are exact register-slot assumptions (`gprs[8]`, `gprs[14]`), config-dependent trampoline semantics, and ABI sensitivity of the emitted 6-byte `brcl` NOP/call pattern.
