# Research: sources/bpf-next/arch/s390/include/asm/extable.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/extable.h`
Purpose/role: runtime exception-table entry definition and search/fixup API. It declares `struct exception_table_entry`, extable bounds, `s390_search_extables()`, `extable_fixup()`, `swap_ex_entry_fixup()`, and BPF-specific fixup hooks.

Dependencies/integration: pairs with the emit-side macros from `asm-extable.h` and the trap/fixup engine. Study note: entries are relative, not absolute, and s390 extends generic extables with `type` and `data` payload fields.
