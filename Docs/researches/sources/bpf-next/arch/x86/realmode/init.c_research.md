# Research: sources/bpf-next/arch/x86/realmode/init.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/realmode/init.c`
Purpose: allocate, populate, relocate, and permission-harden the low-memory real-mode trampoline blob used for AP startup, wakeup, and reboot paths. Important symbols: `real_mode_header`, `trampoline_cr4_features`, `trampoline_pgd_entry`, `reserve_real_mode()`, `load_trampoline_pgtable()`, `setup_real_mode()`, `set_real_mode_permissions()`, `init_real_mode()`. Dependencies: memblock early allocation, `real_mode_blob`/`real_mode_relocs` from `rmpiggy.S`, x86 CR3/CR4/TLB helpers, SEV/SME helpers, boot page tables. Integration role: bridges build-time blob/linker metadata with runtime low-memory placement and page-table setup. Risks/study notes: ordering is critical; relocation and permission setup must happen after copying; encrypted-memory handling diverges for SME vs SEV; x86_64 path explicitly clears PCID and mirrors kernel PGD entries into the trampoline PGD.
