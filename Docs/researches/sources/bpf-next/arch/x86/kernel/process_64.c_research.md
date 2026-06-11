# Research: sources/bpf-next/arch/x86/kernel/process_64.c

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/process_64.c`
- Purpose: 64-bit-specific task switch, FS/GS base management, PKRU handling, personality transitions, compat thread start helpers, and `do_arch_prctl_64()`.
- Important symbols/config: `save_fsgs()`, `current_save_fsgs()`, `x86_fsgsbase_load()`, `x86_fsbase/gsbase_{read,write}_task`, `start_thread_common()`, `__switch_to()`, `set_personality_64bit()`, `set_personality_ia32()`, `do_arch_prctl_64()`. `CONFIG_COMPAT`, `CONFIG_CHECKPOINT_RESTORE`, `CONFIG_ADDRESS_MASKING`, `CONFIG_X86_X32_ABI`, `CONFIG_IA32_EMULATION` gate many ABI paths.
- Dependencies/integration: depends on FSGSBASE availability, FRED/Xen GS semantics, PKRU hardware state, vdso images, shadow-stack prctl, LAM/MM context flags, and TLS/LDT descriptors.
- Risks: FS/GS selector/base semantics are subtle on non-FSGSBASE and on CPUs with `X86_BUG_NULL_SEG`; prctl paths must preserve ptrace/user ABI expectations. `__switch_to()` is hot and tightly ordered.
- Study notes: the most important split is selector-based TLS versus base-based 64-bit TLS, and how Linux preserves both across context switches and ptrace/prctl updates.
