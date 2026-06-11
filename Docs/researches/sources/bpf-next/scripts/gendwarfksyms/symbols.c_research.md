# Research: sources/bpf-next/scripts/gendwarfksyms/symbols.c

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/gendwarfksyms/symbols.c`
- Purpose: manages exported-symbol state, including names from stdin, addresses from ELF symtabs, fallback pointer DIEs, and final CRCs.
- Important symbols: `symbol_read_exports()`, `symbol_read_symtab()`, `symbol_get()`, `symbol_set_die()`, `symbol_set_ptr()`, `symbol_set_crc()`, `symbol_print_versions()`. `SYMBOL_PTR_PREFIX` normalization makes `__gendwarfksyms_ptr_foo` map back to `foo`.
- Dependencies/integration: feeds `dwarf.c` with symbol lookup/matching and receives computed CRCs from `types.c`. Uses libelf to iterate global symbols, including extended section indexes.
- Risks/study notes: same-address aliases are deliberately coalesced so one type/CRC can apply to multiple symbol names. The matching rules are name- and address-sensitive; odd symtab layouts can produce warnings or ambiguous propagation.
