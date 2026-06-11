# Research: sources/bpf-next/tools/objtool/klp-post-link.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/objtool/klp-post-link.c`
- Purpose: final livepatch post-link fixer that converts intermediate `__klp_relocs` entries into real livepatch relocation sections and marks placeholder symbols/relocs appropriately.
- Important symbols: `fix_klp_relocs()`, `cmd_klp_post_link()`.
- Dependencies: objtool ELF/warn/util/livepatch headers, `gelf_update_sym`, `linux/livepatch_external.h`.
- Integration role: last pipeline stage after module link; creates `.klp.rela.*` sections with `SHF_RELA_LIVEPATCH`, updates KLP symbols to `SHN_LIVEPATCH`, and disables original fallback relocs by zeroing reloc type.
- Risks/study notes: assumes strict intermediate symbol name format `.klp.sym.mod.sym,pos`; malformed `__klp_relocs` is fatal; it mutates live symbols and base-section relocations in place.
