# Research: sources/binutils-gdb/gdb/tid-parse.h

Source group: `group-000394-0aa5e7ae9043`
Grouped report: `Docs/researches/groups/group-000394-0aa5e7ae9043_research.md`

## `sources/binutils-gdb/gdb/tid-parse.h`
Purpose: public interface for parsing single thread IDs and thread/range lists. Important symbols: `parse_thread_id`, `is_thread_id`, class `tid_range_parser`, `tid_is_in_list`, and parser-state helpers like `in_star_range`, `skip_range`, `tid_is_qualified`. Dependencies: `cli/cli-utils.h` plus forward declaration of `thread_info`. Integration: lets command code iterate either one concrete thread at a time or compact ranges without duplicating tokenization rules. Risks/study notes: `tid_range_parser` is intentionally stateful and non-copyable; callers must `init` before use when default-constructing.
