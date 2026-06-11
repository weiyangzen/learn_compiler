# Research: sources/binutils-gdb/sim/igen/table.h

Source group: `group-000618-c66c546423f2`
Grouped report: `Docs/researches/groups/group-000618-c66c546423f2_research.md`

## `sources/binutils-gdb/sim/igen/table.h`
- Purpose: public interface and grammar notes for the table parser.
- Key symbols/config: opaque `table`; `table_entry_type` (`table_colon_entry`, `table_code_entry`); `table_entry` with `file`, `line`, `nr_fields`, `field`; `table_include` search list; parser and debug function declarations.
- Dependencies/integration: relies on `line_ref` and `lf`; comments document the accepted source grammar, especially code blocks and `# <line> "<file>"` directives.
- Risks/study notes: header promises `table_expand_field`, but that implementation is not visible in the provided subset; consumers should treat parsed fields as pointers into mutable parser-owned storage, not stable copies.
