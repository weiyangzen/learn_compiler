# Research: sources/binutils-gdb/readline/readline/tilde.c

Source group: `group-000592-443e5ac5351b`
Grouped report: `Docs/researches/groups/group-000592-443e5ac5351b_research.md`

## `sources/binutils-gdb/readline/readline/tilde.c`
- Purpose: standalone tilde expansion implementation for `~`, `~/...`, and `~user/...`, with hooks for custom expansion syntax.
- Important symbols/config: hook globals `tilde_expansion_preexpansion_hook` and `tilde_expansion_failure_hook`, configurable `tilde_additional_prefixes/suffixes`, and helpers `tilde_find_prefix`, `tilde_find_suffix`, `isolate_tilde_prefix`, `glue_prefix_and_suffix`.
- Dependencies/integration: uses shell helpers `sh_get_env_value` and `sh_get_home_dir`, passwd lookups (`getpwnam`, `endpwent`), and `xmalloc`/`xrealloc`. `tilde_expand_word` is the primitive; `tilde_expand` scans whole strings and expands each tilde word.
- Risks: global hooks/config arrays are process-wide and not thread-safe; passwd DB lookup is synchronous; expansion ownership is always heap-allocated; Cygwin has a special `/` handling branch to avoid `//` semantics; the `#if TEST` harness uses obsolete `gets`, but only in test code.
- Study notes: the split between “scan for expandable segment” and “expand one tilde word” is clean and is the main reuse boundary.
