# Research: sources/bpf-next/arch/x86/kernel/asm-offsets_32.c

Source group: `group-000923-a33962e94028`
Grouped report: `Docs/researches/groups/group-000923-a33962e94028_research.md`

## `sources/bpf-next/arch/x86/kernel/asm-offsets_32.c`
- Purpose: 32-bit-specific supplement for `asm-offsets.c`, emitting offsets used by 32-bit entry, suspend, EFI, and stack-switch assembly.
- Important symbols/configuration: `foo()`, `PT_*` register offsets for `pt_regs`, `saved_context_gdt_desc`, `TSS_entry2task_stack`, `EFI_svam`.
- Dependencies: `pt_regs`, `saved_context`, `cpu_entry_area`, `efi_runtime_services_t`, `offsetofend()`, and 32-bit `ucontext`/EFI headers.
- Integration role: supplies constants for 32-bit entry/exit paths and resume code, especially the offset from entry stack to the task stack copy stored in TSS.
- Risks: tightly coupled to fragile entry-stack/TSS layout; the `#error` guard shows it must only be compiled through the top-level offset generator.
- Study notes: `TSS_entry2task_stack` is the most conceptually important emitted value because it explains how 32-bit entry asm finds the task stack after entering on the per-CPU entry stack.
