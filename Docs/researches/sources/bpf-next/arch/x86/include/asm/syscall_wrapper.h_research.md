# Research: sources/bpf-next/arch/x86/include/asm/syscall_wrapper.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/syscall_wrapper.h`
- x86-specific `SYSCALL_DEFINE*` plumbing. Generates pt_regs-based stubs for native, ia32 compat, and x32 compat ABIs, handling register decoding, sign extension, and conditional syscall availability.
- Integration is syscall declaration codegen across the entire arch. Risk: macro complexity is high, ABI register mapping differs by personality, and symbol naming conventions are essential for `COND_SYSCALL()` and tooling.
