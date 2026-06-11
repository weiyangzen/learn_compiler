# Research: sources/bpf-next/tools/lib/subcmd/parse-options.c

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/subcmd/parse-options.c`
Purpose: full-featured command-line option parser supporting short/long options, negation, optional args, exclusivity, callbacks, usage rendering, and subcommand-aware help. Important symbols: `parse_options[_subcommand]()`, `parse_short_opt()`, `parse_long_opt()`, `get_value()`, `usage_with_options_internal()`, and helper setters `set_option_flag()` / `set_option_nobuild()`. Dependencies/integration: tightly coupled to `parse-options.h`, `subcmd_config`, `pager`, and `subcmd-util`; it is the main CLI parsing engine for tools using `libsubcmd`. Risks/study notes: logic is intentionally dense and stateful (`parse_opt_ctx_t`), so option-flag interactions such as `PARSE_OPT_NOBUILD`, negation, and exclusivity are the key study area; many error/help paths call `exit()`, which makes this parser framework-style rather than embeddable.
