# Research: sources/bpf-next/arch/x86/include/asm/paravirt.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/paravirt.h`
High-level paravirt wrapper layer exposing TLB flushes, CR/MSR/debug register access, descriptor-table updates, page-table writes, IRQ enable/disable/save, context-switch hooks, and lazy MMU mode through `pv_ops`. Depends heavily on `CONFIG_PARAVIRT`, `CONFIG_PARAVIRT_XXL`, `PVOP_*` macros, and many x86 MM/CPU types. Integration role: central abstraction that lets Xen/KVM/native patch privileged operations at runtime. Risk/study note: many wrappers use `ALT_NOT_XEN` fallbacks; correctness depends on alternative patching and exact calling conventions.
