# Research: sources/babeltrace/src/argpar/argpar.c

Source group: `group-000007-6c2698305235`
Grouped report: `Docs/researches/groups/group-000007-6c2698305235_research.md`

## `sources/babeltrace/src/argpar/argpar.c`
- Purpose: C implementation of an iterator-based command-line parser supporting short groups, long options, option arguments, and non-option items.
- Important symbols: opaque types `argpar_iter`, `argpar_item_*`, `argpar_error`; internal helpers `find_descr`, `parse_short_opt_group`, `parse_long_opt`, `set_error`; public API entrypoints `argpar_iter_create`, `argpar_iter_next`, destroy/accessor functions. Visibility is hidden outside Windows via `__attribute__((visibility("hidden")))`.
- Dependencies/integration/risk: depends only on libc and the public header, so it is a small reusable utility library (`argpar/libargpar.la`). Parsing behavior is intentionally simple: `-` and `--` are treated as non-options, there is no generic escape for option-like positional args, and descriptor lookup returns the first duplicate match. Memory ownership is careful, but error/index semantics around grouped short options are worth studying.
