# Research: sources/binutils-gdb/gdb/findcmd.c

Source group: `group-000307-e21aaf48127f`
Grouped report: `Docs/researches/groups/group-000307-e21aaf48127f_research.md`

## `sources/binutils-gdb/gdb/findcmd.c`
- Purpose: implements the CLI `find` command for searching inferior memory for byte patterns.
- Key symbols: `put_bits` serializes integer values in target byte order; `parse_find_args` parses `/b|h|w|g`, `/MAX-COUNT`, address range, and expressions into a byte pattern; `find_command` drives repeated `target_search_memory`.
- Dependencies: expression parsing/evaluation (`parse_to_comma_and_eval`, `value_as_*`), target endianness from `gdbarch_byte_order`, memory search via `target_search_memory`, convenience vars via `lookup_internalvar`.
- Integration role: user-facing memory search command; updates `$_` with last match and `$numfound` with total hits.
- Risks: parsing uses `atoi` for max count despite `ULONGEST` storage; `/b` path pushes `LONGEST` into a byte vector without explicit range checking; overlapping matches are allowed because next search resumes one byte after the prior match.
- Study note: without an explicit size suffix, expression contents are taken from typed value bytes, so C literals/strings search for target-typed encodings, including trailing `'\0'` for string literals.
