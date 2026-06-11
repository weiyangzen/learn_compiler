# Research: sources/babeltrace/src/common/common.c

Source group: `group-000011-149f36b0923d`
Grouped report: `Docs/researches/groups/group-000011-149f36b0923d_research.md`

## `sources/babeltrace/src/common/common.c`
- Purpose: central C utility implementation for terminal colors, plugin/home paths, string/path helpers, LTTng live URL parsing, star-glob matching, custom formatting, file/string helpers, and process abort behavior.
- Important symbols/configuration: `bt_common_color_ctor()` is a constructor that precomputes ANSI code tables; behavior is influenced by `TERM`, `BABELTRACE_TERM_COLOR`, `BABELTRACE_TERM_COLOR_BRIGHT_MEANS_BOLD`, and `BABELTRACE_EXEC_ON_ABORT`; plugin paths are built from `BABELTRACE_PLUGINS_DIR`, `HOME`, and `/.local/lib/babeltrace2/plugins`.
- Dependencies/integration: pulls in GLib heavily (`GString`, `GPtrArray`, `g_spawn_command_line_sync`, string helpers), platform shims from `compat/*`, and logging via `logging/log.h`; many declarations are exported through `common/common.h`.
- Risks: several helpers require strict caller discipline: `bt_common_sep_digits()` needs extra buffer space, `bt_common_normalize_star_glob_pattern()` mutates in place, `bt_common_custom_vsnprintf()` aborts on unsupported/invalid format specifiers, and `bt_common_parse_lttng_live_url()` does only the grammar visible here.
- Study notes: the star-glob matcher is a manual backtracking matcher supporting only `*` plus escaped literals; path normalization is lexical only and explicitly does not resolve symlinks; color support is cached after first detection and requires both stdout and stderr to be real TTYs.
