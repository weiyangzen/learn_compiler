# Research: sources/bpf-next/include/asm-generic/early_ioremap.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/early_ioremap.h`
- Purpose: declarations for temporary early-boot physical mappings before normal `ioremap()` is available.
- Key symbols/config: `early_ioremap`, `early_memremap*`, `early_iounmap`, `early_memunmap`; init hooks enabled only with `CONFIG_GENERIC_EARLY_IOREMAP && CONFIG_MMU`.
- Dependencies/integration: used during early boot, firmware parsing, and paging setup.
- Risks/study notes: init hooks degrade to no-ops when unsupported; callers must not assume availability of `copy_from_early_mem()` unless the config path is active elsewhere.
