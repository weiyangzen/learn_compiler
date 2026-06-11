# Research: sources/bpf-next/scripts/dtc/fdtput.c

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/dtc/fdtput.c`
- Purpose: mutable CLI utility to write property values or create nodes inside a DTB file.
- Important symbols/config: `enum oper_type` selects property write vs node creation; `encode_value()` packs CLI arguments into binary/string property payloads; `-p` auto-creates missing path components.
- Dependencies/integration: relies on writable libfdt APIs like `fdt_setprop`, `fdt_add_subnode`, `fdt_subnode_offset_namelen`; reads/writes whole blobs via `utilfdt_read/write`.
- Risks: integer encoding only writes 1-byte or 4-byte values despite help mentioning sizes like 2; the code emits an “Out of mmory” typo and uses `sscanf()` without robust range validation.
- Study notes: `create_node()` mutates the provided node path string in place by inserting `'\0'` at the last slash.
