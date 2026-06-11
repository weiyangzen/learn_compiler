# Research: sources/bpf-next/drivers/zorro/gen-devlist.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/drivers/zorro/gen-devlist.c`
- Purpose: host utility that parses `zorro.ids` and emits macro-based `devlist.h` for manufacturer/product string tables.
- Dependencies/integration: used only at build time by the Zorro Makefile; enforces `MAX_NAME_SIZE` and a strict line format, escaping quotes through `pq()`. Risks/study notes: parsing is intentionally brittle and will fail the build on malformed input; name shortening only strips bracketed suffixes before rejecting overlong entries.
