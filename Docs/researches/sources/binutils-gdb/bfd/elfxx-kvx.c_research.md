# Research: sources/binutils-gdb/bfd/elfxx-kvx.c

Source group: `group-000134-dcc119a6ffea`
Grouped report: `Docs/researches/groups/group-000134-dcc119a6ffea_research.md`

## `sources/binutils-gdb/bfd/elfxx-kvx.c`
- Purpose: KVX ELF backend helper implementation. This chunk covers overflow checking, generic addend insertion using HOWTO metadata, and Linux core-note parsing for KVX.
- Important symbols: `kvx_unsigned_overflow` and `kvx_signed_overflow` perform width checks; `_bfd_kvx_elf_put_addend` applies reloc addends into instruction/data storage using `howto`; `_bfd_kvx_elf_grok_prstatus` and `_bfd_kvx_elf_grok_psinfo` decode ELF core dump notes for register/process metadata.
- Dependencies: relies on BFD endianness-aware accessors (`bfd_get_16/32/64`, `bfd_put_*`), relocation-size introspection (`bfd_get_reloc_size`), HOWTO fields (`rightshift`, `bitpos`, `dst_mask`, `complain_on_overflow`), and ELF core helpers like `_bfd_elfcore_make_pseudosection` and `_bfd_elfcore_strndup`.
- Integration role: `_bfd_kvx_elf_put_addend` is the procedural counterpart to the declarative KVX HOWTO table, providing the write-path when plain generic relocation handling is insufficient. The note parsers plug KVX into BFD’s core-file reader by populating standard core metadata and `.reg` pseudo-sections.
- Core-file specifics: `prstatus` expects `descsz == 680`, extracts signal, LWP id, and a 560-byte register block at offset 112; `psinfo` expects `descsz == 136`, extracts pid, program name, and command line, then trims one trailing space.
- Risks: `_bfd_kvx_elf_put_addend` assumes limited HOWTO shapes and explicitly notes that generic/non-right-aligned cases are not broadly supported; unsupported overflow modes abort; some instruction/data distinction is inferred from `src_mask`/`dst_mask`, which is compact but brittle.
- Study notes: this file is best read together with `elfxx-kvx-relocs.h`; the HOWTO table describes the encoding, and `_bfd_kvx_elf_put_addend` shows how those fields are interpreted at runtime.
