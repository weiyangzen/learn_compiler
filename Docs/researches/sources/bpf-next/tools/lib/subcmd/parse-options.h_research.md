# Research: sources/bpf-next/tools/lib/subcmd/parse-options.h

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/subcmd/parse-options.h`
Purpose: declarative API for describing CLI options and parser behavior. Important symbols: enums `parse_opt_type`, `parse_opt_flags`, `parse_opt_option_flags`, `struct option`, `struct parse_opt_ctx_t`, and the large family of `OPT_*` initializer macros. Dependencies/integration: consumed by `parse-options.c` and all callers defining option tables. Risks/study notes: macro-heavy interface encodes type checks with `__builtin_types_compatible_p`; `OPT_CALLBACK_DEFAULT_NOOPT` uses `.arg` instead of `.argh`, which appears to be a visible initializer typo.
