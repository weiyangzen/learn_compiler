# Research: sources/binutils-gdb/ld/testsuite/ld-s12z/reloc-pc-rel-7-15.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s12z/reloc-pc-rel-7-15.s`
Purpose: tests `R_S12Z_PCREL_7_15` on a hand-emitted branch-like encoding labeled `BLE`. Important configuration is relocation at `here+1` to `foo`. Integration role: validates linker computation into a packed PC-relative bitfield. Risk: bitfield placement is architecture-specific and easy to regress.
