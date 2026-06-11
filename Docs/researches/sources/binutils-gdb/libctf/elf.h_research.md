# Research: sources/binutils-gdb/libctf/elf.h

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/elf.h`
- Local ELF type shim used by libctf for symbol-table handling without depending directly on system ELF headers.
- Defines `Elf32_*`/`Elf64_*` word/address/section types, `SHN_EXTABS`, and packed `Elf32_Sym`/`Elf64_Sym` layouts. Integration role is ABI/binary-tooling critical: `ctf_serialize.c` and `ctf-util.c` assume these layouts when interpreting symbol tables.
