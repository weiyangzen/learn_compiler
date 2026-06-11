# Research: sources/bcc/libbpf-tools/filelife.h

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/filelife.h`
- Purpose/role: shared event ABI for file lifetime output.
- Key points: `struct event` contains a `struct full_path fname`, task name, lifetime in ns, and TGID; it includes `path_helpers.h`, so path encoding is delegated there. Study note: full-path rendering is not raw string-only; userspace interprets a structured `full_path` object.
