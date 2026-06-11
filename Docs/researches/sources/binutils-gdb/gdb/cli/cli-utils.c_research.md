# Research: sources/binutils-gdb/gdb/cli/cli-utils.c

Source group: `group-000289-985783d0fdab`
Grouped report: `Docs/researches/groups/group-000289-985783d0fdab_research.md`

## `sources/binutils-gdb/gdb/cli/cli-utils.c`
- Purpose: provides low-level CLI parsing/utilities for numbers, ranges, option-token matching, argument extraction, whitespace trimming, and standardized error/help text.
- Important symbols: `get_ulongest`, `get_number_trailer`, `get_number`; `number_or_range_parser` implements incremental `N` and `N-M` parsing with awareness of `-option` ambiguity; `report_unrecognized_option_error` emits styled help guidance; `extract_arg` and `check_for_argument` are used widely by option/scripting code; `validate_flags_qcs` checks mutually exclusive `-c/-s`.
- Dependencies: uses convenience-variable and history lookups from value/internals, command styling, UI output, and common string helpers like `skip_spaces`.
- Integration role: shared tokenization/parsing substrate for many CLI commands, especially anything that accepts numeric selectors or basic option words.
- Risks: `get_number_trailer` returns `0` for several parse failures instead of always throwing, so callers must treat zero carefully. Range parsing intentionally refuses some `-` forms when they look like options; commands relying on negative numbers need the documented special handling.
- Study notes: `get_ulongest` throws on malformed input while `get_number_trailer` is more permissive/legacy-oriented; this split explains why newer code prefers the former.
