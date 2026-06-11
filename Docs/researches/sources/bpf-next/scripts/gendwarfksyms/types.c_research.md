# Research: sources/bpf-next/scripts/gendwarfksyms/types.c

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/gendwarfksyms/types.c`
- Purpose: turns cached DIE fragments into reusable type expansions and computes symbol CRCs from fully expanded type strings.
- Important symbols:
  - `type_expansion` and `type_map`: store the longest known expansion per named type.
  - `type_expand()` / `__type_expand()`: convert DIE fragments into either literal text or type references like `s#name`, `u#name`, `e#name`, `t#name`.
  - `type_parse()`: parses kABI type-string overrides into the same fragment form.
  - `calculate_version()`: recursively expands references once per calculation and feeds zlib `crc32`.
- Dependencies/integration: consumes `die_map` built by `dwarf.c`, stable overrides from `kabi.c`, and symbol identities from `symbols.c`. `generate_symtypes_and_versions()` is the public orchestration entry point.
- Risks/study notes: expansion chooses the longest available cached form for a type, which is a policy choice worth remembering when multiple partial expansions exist. Override parsing is hand-written and assumes a constrained reference syntax.
