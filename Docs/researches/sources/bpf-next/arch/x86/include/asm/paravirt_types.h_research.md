# Research: sources/bpf-next/arch/x86/include/asm/paravirt_types.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/paravirt_types.h`
Defines the paravirt ABI structures (`pv_cpu_ops`, `pv_irq_ops`, `pv_mmu_ops`, `paravirt_patch_template`) plus the dense `PVOP_*` macro machinery and callee-save thunk generators. Dependencies include `alternative`, `nospec`, page-table types, descriptor types, and architecture-specific register-clobber rules. Integration role: this is the binary/tooling-sensitive contract used to patch indirect calls into direct calls or inline alternatives. Risk: the asm macro layer is extremely calling-convention-sensitive across x86_32/x86_64, CET/IBT, and `CONFIG_ZERO_CALL_USED_REGS`.
