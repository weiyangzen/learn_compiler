# Research: sources/bpf-next/arch/alpha/kernel/module.c

Source group: `group-000678-a82547cd5dbd`
Grouped report: `Docs/researches/groups/group-000678-a82547cd5dbd_research.md`

## `sources/bpf-next/arch/alpha/kernel/module.c`
Purpose: Alpha ELF module relocation support, especially GOT sizing and relocation application.
Important symbols: `struct got_entry`, `module_frob_arch_sections`, `process_reloc_for_got`, `apply_relocate_add`.
Dependencies/integration: works on ELF64 Alpha relocations (`R_ALPHA_*`), mutates the `.got` section header before final layout, and uses `me->arch.gotsecindex`.
Risks/study notes: clever but non-obvious trick stores GOT offset inside high unused bits of `r_info`; relocation code handles Alpha-specific GP-relative forms and explicitly rejects overflow/unknown relocation types.
