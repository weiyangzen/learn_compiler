# Research: sources/bpf-next/arch/x86/include/asm/pkeys.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/pkeys.h`
Provides x86 protection-key policy helpers: maximum key count, execute-only pkey selection, mprotect override, per-mm allocation bitmap management, and VMA pkey extraction. Depends on `X86_FEATURE_OSPKE` and `mm->context` layout. Integration role: arch-specific implementation layer for Linux pkey syscalls and VMA state. Risk: key 0 is implicitly allocated and execute-only keys are intentionally hidden from user interfaces.
