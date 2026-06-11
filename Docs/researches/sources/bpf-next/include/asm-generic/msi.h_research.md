# Research: sources/bpf-next/include/asm-generic/msi.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/msi.h`
- Purpose: generic structure for MSI allocation metadata.
- Key symbols/config: `msi_alloc_info_t`, `NUM_MSI_ALLOC_SCRATCHPAD_REGS`, flags `MSI_ALLOC_FLAGS_PROXY_DEVICE` and `MSI_ALLOC_FLAGS_FIXED_MSG_DATA`; active under `CONFIG_GENERIC_MSI_IRQ`.
- Dependencies/integration: used by MSI domain allocation paths.
- Risks/study notes: scratchpad slots are intentionally generic and arch/domain-specific; changing count impacts callers and embedded assumptions.
