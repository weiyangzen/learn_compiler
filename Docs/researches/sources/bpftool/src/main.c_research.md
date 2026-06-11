# Research: sources/bpftool/src/main.c

Source group: `group-004685-4db316d046a3`
Grouped report: `Docs/researches/groups/group-004685-4db316d046a3_research.md`

## `sources/bpftool/src/main.c`
- Purpose: top-level CLI entrypoint: global option parsing, command dispatch, JSON writer lifecycle, version reporting, and batch-file execution.
- Important symbols/config: global flags (`json_output`, `show_pinned`, `block_mount`, `verifier_logs`, `use_loader`, `sign_progs`, etc.) become shared process state for all subcommands; `commands[]` is the top-level object dispatcher; `do_batch()` implements a simple shell-like batch parser with continuation support.
- Dependencies/integration: depends on every command module through `main.h`; wires libbpf debug output via `libbpf_set_print(print_all_levels)`; owns `base_btf` lifetime and signing key/cert argument validation.
- Risks/study notes: batch parsing is intentionally simple and not shell-compatible, so quoting/escaping/comments are lossy (`#` comments are stripped before quote awareness, no escape syntax); global mutable state makes command behavior process-wide and order-sensitive; bootstrap mode is inferred from missing function pointers in `commands[]`.
