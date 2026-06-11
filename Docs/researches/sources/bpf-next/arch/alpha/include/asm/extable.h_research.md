# Research: sources/bpf-next/arch/alpha/include/asm/extable.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/extable.h`
Purpose: defines Alpha exception-table entry encoding and fixup logic. Key symbols: `struct exception_table_entry`, `fixup_exception()`, `swap_ex_entry_fixup()`, `ARCH_HAS_RELATIVE_EXTABLE`. Depends on Alpha load/fixup encoding conventions; role is enabling fault-tolerant user accesses and LL/SC retry paths. Risks/study: `fixup` is deliberately arranged like a MEM-format instruction, so layout changes would break assembly-side producers.
