# Research: sources/bpf-next/lib/parser.c

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/parser.c`
Purpose: simple kernel string parser for option tokens, numeric substrings, wildcards, and substring duplication/copying.
Important symbols: `match_one()` implements minimal `%s/%d/%u/%o/%x/%%` pattern matching with up to `MAX_OPT_ARGS`; `match_token()` scans a token table until a pattern matches; numeric converters include `match_int`, `match_uint`, `match_u64`, `match_octal`, `match_hex`; utility helpers are `match_wildcard`, `match_strlcpy`, and `match_strdup`.
Dependencies: `substring_t`, `match_table_t`, `simple_strto*`, `kstrtou*`, `kmemdup_nul`.
Integration role: shared parser used by mount and other string-option consumers that want lightweight token tables instead of full parsers.
Risks: `match_one()` is intentionally limited and not a general format parser; `%s` requires non-empty input; numeric parsing copies into a fixed `NUMBER_BUF_LEN` buffer and returns `-ERANGE` if the substring is too long.
Study notes: matching is positional and exact outside format escapes; `match_wildcard()` is a small backtracking matcher only for `*` and `?`.
