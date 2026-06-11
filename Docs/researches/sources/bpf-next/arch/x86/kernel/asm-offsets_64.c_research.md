# Research: sources/bpf-next/arch/x86/kernel/asm-offsets_64.c

Source group: `group-000923-a33962e94028`
Grouped report: `Docs/researches/groups/group-000923-a33962e94028_research.md`

## `sources/bpf-next/arch/x86/kernel/asm-offsets_64.c`
- Purpose: 64-bit-specific supplement for `asm-offsets.c`, emitting offsets for `pt_regs`, `saved_context`, and optional paravirt/KVM guest fields.
- Important symbols/configuration: `main()`, `pt_regs_*` offsets, `saved_context_*` offsets, optional `PV_IRQ_save_fl`, `KVM_STEAL_TIME_preempted`.
- Dependencies: `pt_regs`, `saved_context`, paravirt patch template, KVM steal-time struct, and config guards for `CONFIG_PARAVIRT`, `CONFIG_DEBUG_ENTRY`, `CONFIG_KVM_GUEST`.
- Integration role: feeds 64-bit entry/suspend/paravirt asm with stable numeric layout information.
- Risks: small file but high ABI sensitivity; bad offsets corrupt low-level state restore paths.
- Study notes: unlike the 32-bit companion, this is mainly straightforward register/save-area metadata emission with minimal policy.
