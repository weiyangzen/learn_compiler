# Research: sources/binutils-gdb/gold/dynobj.cc

Source group: `group-000432-50e17de3a70a`
Grouped report: `Docs/researches/groups/group-000432-50e17de3a70a_research.md`

## `sources/binutils-gdb/gold/dynobj.cc`
Purpose: ET_DYN/shared-object support inside gold: reading dynamic symbols and version metadata from input DSOs, computing output hash tables, and building ELF version sections.

Important symbols/configuration:
- `Dynobj` sets default `soname_`, tracks `DT_NEEDED`, and exposes ELF/GNU hash builders.
- `Sized_dynobj<size, big_endian>` reads `SHT_DYNSYM`/fallback `SHT_SYMTAB`, GNU version sections, `SHT_DYNAMIC`, and populates `Read_symbols_data`.
- `find_dynsym_sections`, `read_dynsym_section`, `read_dynamic`, `base_read_symbols`, `do_add_symbols`.
- Hash builders: `compute_bucket_count`, `elf_hash`, `gnu_hash`, `create_elf_hash_table`, `create_gnu_hash_table`.
- Versioning machinery: `Verdef`, `Verneed`, `Versions`, including `.gnu.version`, `.gnu.version_d`, `.gnu.version_r` serialization.

Dependencies:
- `parameters.h`, `script.h`, `symtab.h`, `dynobj.h`, `elfcpp.h`.
- Relies on `Object`/`Sized_relobj_file` interfaces and global `parameters`.

Integration role:
- This is the loader/parser path for shared-library metadata during linking, and also the producer for dynamic linker tables in the final output.
- `Versions` ties version scripts plus symbol-table state into emitted ELF version sections.

Risks:
- Many structural assumptions are hard failures: expected section types, links, version record layouts, `DT_NULL` termination.
- GNU hash generation mutates symbol order/index assignment; consumers must respect this exact ordering.
- `make_verdef_map`/`make_verneed_map` use offset walking with strict bounds checks; malformed inputs are rejected early.
- `compute_bucket_count` is heuristic and intentionally not optimized.

Study notes:
- Split the file mentally into three domains: input DSO parsing, hash-table generation, and symbol-version section generation.
- The fallback from missing `SHT_DYNSYM` to `SHT_SYMTAB` is a notable compatibility path for archive-contained DSOs.
