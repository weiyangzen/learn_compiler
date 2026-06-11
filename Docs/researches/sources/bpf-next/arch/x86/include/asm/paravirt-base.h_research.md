# Research: sources/bpf-next/arch/x86/include/asm/paravirt-base.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/paravirt-base.h`
Declares the minimal paravirtual base ABI: `struct paravirt_callee_save`, `struct pv_info`, `pv_info`, `paravirt_ret0()`, and spinlock capability setup. Config gates include `CONFIG_PARAVIRT`, `CONFIG_PARAVIRT_XXL`, and `CONFIG_PARAVIRT_SPINLOCKS`. Integration role: shared metadata and lightweight hooks used by higher paravirt layers. Study note: `paravirt_nop` maps to `nop_func`, so patched callsites can degrade to no-op stubs.
