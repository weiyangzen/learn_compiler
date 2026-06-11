# Research: sources/bpf-next/arch/arm64/include/asm/dmi.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/dmi.h`
Purpose: arm64 DMI memory mapping/allocation helpers. Key symbols: `dmi_early_remap/unmap`, `dmi_remap/unmap`, `dmi_alloc`. Depends on `ioremap_cache`, `iounmap`, and `kzalloc`; integrates with firmware table parsing where UEFI does not pre-map SMBIOS. Risks/study: mappings are cacheable by design per UEFI expectations noted in the comment.
