# Research: sources/bpf-next/arch/arm/include/asm/text-patching.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/text-patching.h`
Purpose: declarations for runtime and early text patching helpers. Key symbols/config: `patch_text()`, `__patch_text_real()`, inline wrappers `__patch_text()` and `__patch_text_early()` choosing remapped vs direct patching. Dependencies/integration: used by alternatives, bug mitigations, and vector/text runtime updates. Risks/study notes: the `remap` flag is the key difference between normal and very-early patching safety.
