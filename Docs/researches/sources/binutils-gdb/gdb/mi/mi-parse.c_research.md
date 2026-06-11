# Research: sources/binutils-gdb/gdb/mi/mi-parse.c

Source group: `group-000330-12dbb28d654a`
Grouped report: `Docs/researches/groups/group-000330-12dbb28d654a_research.md`

## `sources/binutils-gdb/gdb/mi/mi-parse.c`
- Purpose: parser for raw MI command lines and argument vectors, including token extraction, MI-vs-CLI classification, and normalization of common execution-context options.
- Important symbols/config: `mi_parse_escape`, `mi_parse::parse_argv`, both `mi_parse` constructors, `set_thread_group`, `set_thread`, `set_frame`, `set_language`, and `mi_parse_print_values`.
- Dependencies: MI command table lookup (`mi_cmd_lookup`), CLI utilities (`skip_spaces`, `extract_arg`), and language resolution.
- Integration role: converts a raw command string or programmatic argument vector into a `mi_parse` object consumed by `mi-main.c`; strips `--all`, `--thread-group`, `--thread`, `--frame`, and `--language` before CLI-forwarded commands see them.
- Risks: parse failures in quoted strings or malformed escapes simply abandon `argv` building in `parse_argv`; command-line parsing is manual and sensitive to whitespace/token boundaries; duplicate context options throw immediately.
- Study notes: the split between `m_args` and lazily-built `argv` matters: CLI-routed commands use `args()`, true MI handlers often use parsed `argc/argv`.
