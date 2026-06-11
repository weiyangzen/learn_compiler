# Research: sources/bpf-next/drivers/thunderbolt/property.c

Source group: `group-003369-61f6cca99af7`
Grouped report: `Docs/researches/groups/group-003369-61f6cca99af7_research.md`

## `sources/bpf-next/drivers/thunderbolt/property.c`
- Purpose: parser/formatter/manipulation library for Thunderbolt XDomain property directories.
- Important symbols/config:
  - On-wire structures: `tb_property_entry`, `tb_property_rootdir_entry`, `tb_property_dir_entry`; magic `TB_PROPERTY_ROOTDIR_MAGIC`.
  - Parsing pipeline: `tb_property_parse_dir()` -> `__tb_property_parse_dir()` -> `tb_property_parse()`.
  - Formatting pipeline: `tb_property_format_dir()` -> `__tb_property_format_dir()`, with recursive directory and data payload packing.
  - CRUD/copy helpers: `tb_property_create_dir`, `tb_property_free_dir`, `tb_property_copy_dir`, `tb_property_add_immediate/data/text/dir`, `tb_property_remove`, `tb_property_find`, `tb_property_get_next`.
  - Byte-order conversion is dword-based via `be32_to_cpu_array`/`cpu_to_be32_array`.
- Dependencies: UUID helpers, list management, Thunderbolt property type definitions from public headers.
- Integration role: serialization layer for service/property discovery across XDomain links; also used by `dma_test.c` to publish a property directory.
- Risks:
  - `tb_property_remove()` only `kfree()`s the property and does not free type-specific payloads/directories, unlike `tb_property_free()`, so removal of non-immediate properties leaks memory.
  - `tb_property_add_dir()` does not explicitly set `property->length`; formatting later recomputes it, but the in-memory object itself lacks that metadata.
  - Parser accepts unknown types by downgrading to `TB_PROPERTY_TYPE_UNKNOWN`.
- Study notes: this is a small serialization framework; the recursive block layout comment is the key guide for the formatter.
