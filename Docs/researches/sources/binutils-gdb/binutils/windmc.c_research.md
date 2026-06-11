# Research: sources/binutils-gdb/binutils/windmc.c

Source group: `group-000165-0fb2d7495290`
Grouped report: `Docs/researches/groups/group-000165-0fb2d7495290_research.md`

## `sources/binutils-gdb/binutils/windmc.c`
Purpose: CLI compiler for Windows `.mc` message files into header, RC, binary message-table, and optional debug mapping outputs. Key symbols/config: global option state (`mcset_*`), obstack allocator `res_alloc`, path/file helpers, codepage probing, node/language sorting (`do_sorts`), binary message generation (`mc_generate_bin_item`, `windmc_write_bin`), and `main` for option parsing plus parser invocation. Integration/deps: uses BFD for binary section writing, `winduni` for codepage conversion, `windint` message-table structs, and parser/lexer hooks from `windmc.h`. Risks/study: global mutable state is extensive; `-o` is explicitly unimplemented, UTF-16 input handling frees `buff` immediately after `mc_set_content` so correctness depends on that callee copying data, and output endianness is controlled process-wide.
