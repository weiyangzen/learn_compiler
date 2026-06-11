# Research: sources/bcc/src/cc/common.cc

Source group: `group-000072-200bd83a6944`
Grouped report: `Docs/researches/groups/group-000072-200bd83a6944_research.md`

## `sources/bcc/src/cc/common.cc`
- Purpose: shared utility implementations for CPU topology queries, `/proc` executable lookup, tracefs path discovery, and tracepoint format parsing into C structs.
- Important symbols/configuration: `read_cpu_range()`, `get_online_cpus()`, `get_possible_cpus()`, `get_pid_exe()`, `tracefs_path()`, `tracepoint_format_file()`, and `parse_tracepoint()`; internal `_get_field_kind()` and `get_enum_val_from_btf()` drive tracepoint field reconstruction.
- Dependencies/integration: uses libbpf BTF APIs to resolve enum constants like `TASK_COMM_LEN`; reads kernel tracepoint `format` files from tracefs/debugfs and converts them into source snippets consumed by the frontend.
- Risks: parsing is tightly coupled to the kernel tracepoint text format; `std::stoi` and file parsing assume well-formed input; `get_enum_val_from_btf()` only handles `BTF_KIND_ENUM`, not `ENUM64`; `get_pid_exe()` uses fixed buffer logic around `readlink()`.
- Study notes: the tracepoint parser inserts synthetic padding and rewrites `__data_loc` fields as `int data_loc_*`; it also normalizes small integer field types based on recorded size to avoid endian/offset mismatches.
