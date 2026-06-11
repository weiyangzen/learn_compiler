# Research: sources/binutils-gdb/libctf/testsuite/libctf-writable/symtypetab-nonlinker-writeout.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/symtypetab-nonlinker-writeout.c`
- Strong serialization regression: builds dynamic object/function symbol tables, optionally reports a partial linker symbol set, writes the dict without linker APIs, reopens it, and verifies symbol order/type lookup.
- Key assertion is that non-linker writeout always emits complete indexed, sorted symtypetabs, ignoring reported linker symbols. This directly exercises `ctf_serialize.c` symtypetab-density and indexed-emission logic.
