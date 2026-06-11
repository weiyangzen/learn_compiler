# Research: sources/bpf-next/tools/bpf/bpftool/main.c

Source group: `group-004416-f0bda6c0f992`
Grouped report: `Docs/researches/groups/group-004416-f0bda6c0f992_research.md`

## `sources/bpf-next/tools/bpf/bpftool/main.c`
- Purpose: bpftool process entry point, global option parsing, command dispatch, batch execution, JSON lifecycle management, and version reporting.
- Important symbols: global flags (`json_output`, `pretty_output`, `show_pinned`, `verifier_logs`, `use_loader`, `sign_progs`, etc.), `cmd_select()`, `is_prefix()`, `detect_common_prefix()`, `make_args()`, `do_batch()`, `do_version()`, and `main()`.
- Configuration: parses `--json`, `--pretty`, `--bpffs`, `--mapcompat`, `--nomount`, `--debug`, `--use-loader`, `--sign`, `--base-btf`, plus signing certificate/key paths.
- Dependencies: libbpf version helpers, BTF parsing, shared command implementations declared in `main.h`, and `json_writer`.
- Integration role: central CLI/router for all bpftool subcommands; owns global output state consumed across the codebase.
- Risks: global mutable state makes command code simple but tightly coupled; batch parser is quote-aware but deliberately simple and may not match shell semantics; signing option validation is centralized here, so subcommands assume globals are consistent.
- Study notes: `cmd_select()` and the argument macros in `main.h` define the dominant command-parsing style used everywhere else.
