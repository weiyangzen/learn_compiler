# Research: sources/bpf-next/arch/x86/include/asm/xen/interface_32.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/asm/xen/interface_32.h`
Purpose: 32-bit x86 Xen ABI supplement defining selectors, trap instruction, virtual address windows, register layout, callbacks, and CR3 packing. Important symbols: `FLAT_*` selectors, `TRAP_INSTR`, `struct cpu_user_regs`, `XEN_CALLBACK`, `xen_pfn_to_cr3()`. Dependencies/integration: included only from `interface.h` on `CONFIG_X86_32`; shapes 32-bit PV guest context and hypercall/trap conventions. Risks/study notes: CR3 packing is non-obvious and required for >4G page-directory addresses; any consumer treating CR3 as raw PFN/phys breaks.
