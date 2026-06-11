# Research: sources/bpf-next/scripts/gendwarfksyms/kabi.c

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/gendwarfksyms/kabi.c`
- Purpose: parses and serves stable-kABI override rules stored in `.discard.gendwarfksyms.kabi_rules`.
- Important symbols: rule tags `declonly`, `enumerator_ignore`, `enumerator_value`, `byte_size`, `type_string`; `kabi_read_rules()`; public lookup helpers `kabi_is_declonly()`, `kabi_get_enumerator_value()`, `kabi_get_byte_size()`, `kabi_get_type_string()`.
- Dependencies/integration: uses libelf to find and parse the custom section, then exposes hash-backed lookups for `dwarf.c` and `types.c`. Only active when global `stable` is enabled.
- Risks/study notes: the section format is strict: four NUL-terminated fields per entry and version string `"1"`. Numeric rule values are parsed with `strtoul(..., 10)`, so only decimal values are accepted here.
