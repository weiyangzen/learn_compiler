# Research: sources/bpf-next/arch/x86/lib/msr-reg.S

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/msr-reg.S`
Assembly implementations of `rdmsr_safe_regs` and `wrmsr_safe_regs` for both x86-64 and x86-32. They marshal a `u32 gprs[8]` array into register state, execute the MSR instruction behind an exception-table entry, write back register results, and return `-EIO` on fault. Dependencies are MSR instruction semantics, extable fixups, and architecture-specific calling conventions. Study note: this is ABI-shaped for register-array emulation rather than normal C arguments, so the array layout comment is essential.
