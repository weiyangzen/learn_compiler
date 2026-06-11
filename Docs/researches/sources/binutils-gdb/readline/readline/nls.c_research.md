# Research: sources/binutils-gdb/readline/readline/nls.c

Source group: `group-000590-9129f75dda70`
Grouped report: `Docs/researches/groups/group-000590-9129f75dda70_research.md`

## `sources/binutils-gdb/readline/readline/nls.c`
Purpose: initializes locale state, enables 8-bit/meta behavior, and detects UTF-8/codesets for readline. Important symbols/configuration: `_rl_current_locale`, `_rl_init_locale`, `_rl_init_eightbit`, `_rl_reset_locale`, `utf8locale()`, `_rl_set_localevars()`, and the fallback codeset normalization/parsing logic when `setlocale`/`nl_langinfo` are unavailable.

Dependencies/integration: drives `mbutil.c` via `_rl_utf8locale` and toggles global readline behavior flags like `_rl_meta_flag`, `_rl_convert_meta_chars_to_ascii`, `_rl_output_meta_chars`; uses `sh_get_env_value` and optional `HAVE_LANGINFO_CODESET`. Risks/study notes: locale handling is global and mutable, fallback parsing only recognizes a constrained set of names, and correctness depends on environment variables plus libc behavior matching expectations.
