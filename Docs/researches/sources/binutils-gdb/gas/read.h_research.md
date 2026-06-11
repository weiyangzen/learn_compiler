# Research: sources/binutils-gdb/gas/read.h

Source group: `group-000211-0b5a76daeb49`
Grouped report: `Docs/researches/groups/group-000211-0b5a76daeb49_research.md`

## `sources/binutils-gdb/gas/read.h`
- Purpose: public parser/pseudo-op header for `read.c`.
- Important definitions: lexical bit flags (`LEX_NAME`, `LEX_BEGIN_NAME`, `LEX_EOS`, `LEX_EOL`), character classification macros (`is_name_beginner`, `is_end_of_stmt`, etc.), and whitespace skipping macros.
- Exposed parser state: `input_line_pointer`, `input_from_string`, `lex_type`, include directory tables, `abs_section_offset`, `line_label`, `mri_common_symbol`, `target_big_endian`, `original_case_string`.
- API surface: broad export of parsing helpers, expression/data emitters, include support, temporary ILP helpers, repeat/macro-related entry points, and nearly all portable pseudo-op handlers.
- Integration role: this is the central contract between the core parser and the rest of GAS/targets/backends; target code can call helpers or override behavior through macros defined around these APIs.
- Risks/study notes: many declarations are target-extension seams (`TC_PARSE_CONS_RETURN_TYPE`, `s_desc`, conditional target helpers). Consumers need to respect `input_line_pointer` lifetime rules and statement-ending semantics.
