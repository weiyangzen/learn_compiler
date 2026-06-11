# Research: sources/bpf-next/tools/net/ynl/ynltool/main.c

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/ynltool/main.c`
- Purpose: top-level CLI dispatcher for `ynltool`, handling global options, help/version, JSON mode, and subcommand routing.
- Important symbols: globals `json_wtr`, `pretty_output`, `json_output`, `cmd_select()`, `is_prefix()`, `detect_common_prefix()`, `p_err()`, `p_info()`, command table for `page-pool` and `qstats`.
- Dependencies: `getopt_long`, `json_writer`, command implementations declared in `main.h`.
- Integration role: common frontend that standardizes plain vs JSON error/output behavior and prefix-based command selection.
- Risks/study notes: prefix matching is permissive by design, so ambiguity must be caught explicitly with `detect_common_prefix()` by subcommands. `do_version()` emits `SRC_VERSION` with `jsonw_printf()` rather than quoted string output, so correctness depends on the macro already expanding to JSON-safe text.
