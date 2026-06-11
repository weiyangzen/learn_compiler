# Research: sources/bpftool/src/map.c

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftool/src/map.c`
- Purpose: Implements `bpftool map` subcommands for listing, dumping, updating, creating, pinning, freezing, and element-level access across many BPF map types.
- Important symbols/configuration: `map_is_per_cpu()`, `map_is_map_of_maps()`, `map_type_from_str()`, `parse_elem()`, `map_dump()`, `do_create()`, and the `cmds[]` dispatch table. BTF-aware formatting flows through `get_map_kv_btf()`, `do_dump_btf()`, and `print_key_value()`.
- Dependencies/integration: Heavy libbpf use (`bpf_map_*`, BTF APIs, perf/ring helpers via other commands), shared CLI/global state from `main.h` (`json_output`, `json_wtr`, fd parsers, pinned/ref tables), and `json_writer`.
- Risks and study notes: Per-CPU values require rounded CPU-stride allocation/copying; map-of-maps and prog-array values are parsed as FDs, not raw bytes; output logic has parallel JSON/plain/BTF paths to keep aligned; lifetime handling is subtle because helper functions sometimes `close(fd)` internally and some callers close again.
