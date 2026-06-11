# Research: sources/bcc/libbpf-tools/bashreadline.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/bashreadline.c`
- Purpose/role: CLI loader/attacher for `bashreadline.bpf.c`; discovers where `readline` lives, loads the skeleton, attaches a uprobe, and prints timestamp/PID/command lines.
- Key points: important flow is `parse_arg` -> `find_readline_so`/`find_readline_function_name` -> `ensure_core_btf` -> `bashreadline_bpf__load` -> `bpf_program__attach_uprobe` -> perf-buffer polling. Dependencies are libbpf, `btf_helpers`, `trace_helpers`, and ELF/uprobe helpers; risks/study notes are reliance on `ldd /bin/bash`, symbol-name heuristics (`readline` vs `readline_internal_teardown`), and command-path assumptions (`/bin/bash`, shared library layout).
