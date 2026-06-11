# Research: sources/bpf-next/arch/xtensa/kernel/vmlinux.lds.S

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/kernel/vmlinux.lds.S`
- Purpose: Xtensa kernel linker script, especially vector placement/relocation and init/linker symbol definition.
- Key symbols/config: `MERGED_VECTORS` selects whether vectors are linked directly at runtime addresses or copied there using `__boot_reloc_table`. Defines section ordering, `_vecbase`, `_stext/_etext`, init/data boundaries, and optional XIP relocation entries.
- Dependencies/integration: coordinates directly with `vectors.S`, early boot relocation code, memory reservation code in `setup.c`, and many linker symbols consumed throughout the port.
- Risks/study notes: vector layout and relocation entries are ABI-critical for boot and exception handling. The script also collects `.taglist` into `__tagtable_begin/end`, which is how boot-parameter parsers self-register.
