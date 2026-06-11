# Research: sources/binutils-gdb/binutils/windmc.h

Source group: `group-000165-0fb2d7495290`
Grouped report: `Docs/researches/groups/group-000165-0fb2d7495290_research.md`

## `sources/binutils-gdb/binutils/windmc.h`
Purpose: internal interface for the `windmc` parser/compiler. Key symbols: AST-ish structures `mc_keyword`, `mc_node_lang`, `mc_node`; global state exports like `mc_nodes`, `mcset_custom_bit`, `mcset_max_message_length`; and lexer/parser entry points (`yyparse`, `mc_set_inputfile`, `mc_set_content`). Integration/deps: depends on `winduni.h` for `unichar`, `rc_uint_type`, and language metadata. Risks/study: this is a global-state coordination header; studying how parser code populates `mc_node`/`mc_node_lang` is central to understanding `windmc.c`.
