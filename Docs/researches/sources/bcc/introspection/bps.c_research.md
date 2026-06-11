# Research: sources/bcc/introspection/bps.c

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/introspection/bps.c`
Purpose: command-line “BPF Program Snapshot” tool that lists loaded BPF programs or prints one program’s details plus associated maps. It is a standalone C utility using libbpf APIs, not a BCC Python script.

Important symbols/configuration: `prog_type_strings` and `map_type_strings` map known enum values to display names; `print_all_progs()` iterates `bpf_prog_get_next_id`, and `print_one_prog()` fetches `bpf_prog_info`, retries once if `nr_map_ids` exceeds the provisional array, then prints `bpf_map_info` for each referenced map. Error handling is centralized in `handle_get_next_errno()` and `usage()`.

Dependencies/integration/risk/study notes: depends on kernel support for BPF introspection APIs and on sufficient privilege (`CAP_SYS_ADMIN` per error text). There is a likely bug in `print_one_prog()`: `bpf_map_get_fd_by_id()` failure checks `errno == -ENOENT`, but `errno` is normally positive.
