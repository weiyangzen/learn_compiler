# Research: sources/bpf-next/arch/x86/include/asm/proto.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/proto.h`
- Miscellaneous x86 entry/arch prototypes: syscall entry symbols, NX configuration, reboot-force flag, and `do_arch_prctl_64()`.
- Integration is primarily entry assembly/C linkage; many declarations are instruction boundary markers used elsewhere for stack-gap or syscall-gap checks. Risk: symbol presence is config-gated (`CONFIG_X86_64`, `CONFIG_X86_32`, `CONFIG_IA32_EMULATION`), with compat entry points becoming `NULL` macros when absent.
