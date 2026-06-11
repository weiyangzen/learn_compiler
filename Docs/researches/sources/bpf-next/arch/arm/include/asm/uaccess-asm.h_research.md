# Research: sources/bpf-next/arch/arm/include/asm/uaccess-asm.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/uaccess-asm.h`
Purpose: assembly-side user-access safety helpers, range checks, PAN/domain toggles, and entry/exit save/restore macros. Key symbols/config: `csdb`, `check_uaccess`, `uaccess_mask_range_ptr`, `uaccess_enable/disable`, `uaccess_entry/exit`, and config-conditioned DACR/TTBCR handling for SW PAN or TTBR0 PAN. Dependencies/integration: used from low-level assembly copy/get/put-user paths and exception entry code. Risks/study notes: Spectre mitigations explicitly null out bad pointers and insert `csdb`; PAN implementation differs materially between domain-based and TTBR0-based schemes.
