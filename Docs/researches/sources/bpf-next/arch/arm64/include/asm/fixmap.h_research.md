# Research: sources/bpf-next/arch/arm64/include/asm/fixmap.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/fixmap.h`
Purpose: compile-time fixed virtual-address slots, including permanent and early boot mappings. Key symbols: `enum fixed_addresses`, FDT window sizing via `MAX_FDT_SIZE`, `FIX_TEXT_POKE0`, `FIX_VNCR`, GHES slots, trampolines, boot-time map slots, `__set_fixmap()`. Depends on page-table constants, boot alignment, ACPI/KVM configs, and generic fixmap code; integrates with early boot mapping, text patching, and special per-CPU/per-feature windows. Risks/study: slot order defines virtual layout, so enum changes are ABI-like for early boot code.
