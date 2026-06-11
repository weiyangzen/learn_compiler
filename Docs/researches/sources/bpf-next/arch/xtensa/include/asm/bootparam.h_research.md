# Research: sources/bpf-next/arch/xtensa/include/asm/bootparam.h

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/bootparam.h`
Purpose: defines Xtensa Linux boot parameter tag ABI.
Key pieces: tag IDs like `BP_TAG_COMMAND_LINE`, `BP_TAG_MEMORY`, `BP_TAG_FDT`; `bp_tag_t` and `struct bp_meminfo`; alignment convention is 4 bytes.
Integration/risk/study: consumed by boot loaders/early boot asm, so tag numbers and record layout are stable external ABI.
