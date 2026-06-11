# Research: sources/bpf-next/scripts/dtc/fdtget.c

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/dtc/fdtget.c`
- Purpose: read-only CLI utility for querying DTB node properties, property lists, or subnode lists.
- Important symbols/config: `struct display_info` selects display mode and scalar/string formatting; `show_data()` auto-detects printable strings unless type is forced; `do_fdtget()` iterates node/property argument tuples.
- Dependencies/integration: uses libfdt APIs (`fdt_path_offset`, `fdt_getprop`, property/subnode iterators) plus helpers from `util.h` such as `utilfdt_read()` and `utilfdt_decode_type()`.
- Risks: numeric display guesses default to 4-byte cells when length is divisible by 4, otherwise bytes; subnode listing manually walks tags with a fixed `MAX_LEVEL` 32.
- Study notes: `-d` provides a default output value for missing node/property lookups, which changes failure behavior from hard error to soft output.
