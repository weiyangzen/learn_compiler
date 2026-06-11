# Research: sources/bpf-next/drivers/scsi/aic7xxx/aicasm/aicasm_symbol.h

Source group: `group-003175-02b13478de3e`
Grouped report: `Docs/researches/groups/group-003175-02b13478de3e_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aicasm/aicasm_symbol.h`
- Purpose: type system for assembler symbols, scopes, patches, macros, and critical sections.
- Important symbols/config: `symtype`, `amode_t`, `struct reg_info/field_info/const_info/alias_info/label_info/cond_info/macro_info`, `expression_t`, `scope_t`, `patch_info_t`, list typedefs.
- Dependencies/integration: shared schema for parser, symbol table, and emitter; uses local BSD queue macros.
- Risks/study notes: symbol union layout means code must switch on `symbol->type` correctly before accessing `info.*`; scope/patch structures are compact but central to conditional code elimination in generated sequencer output.
