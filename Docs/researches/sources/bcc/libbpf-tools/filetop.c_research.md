# Research: sources/bcc/libbpf-tools/filetop.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/filetop.c`
- Purpose/role: periodically reads the file I/O hash map, sorts rows, prints a top-like table, then clears the map.
- Key points: rodata sets `target_pid` and `regular_file_only`; `print_stat` walks the map with `bpf_map_get_next_key`, copies values into a fixed local array, sorts by selected metric, prints, then deletes all entries. Risks/study notes: `values[OUTPUT_ROWS_LIMIT]` is a hard cap with no visible guard during collection, so a map containing more rows than the local buffer would overflow userspace memory.
