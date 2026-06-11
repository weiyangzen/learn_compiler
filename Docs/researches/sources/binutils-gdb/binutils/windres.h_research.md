# Research: sources/binutils-gdb/binutils/windres.h

Source group: `group-000165-0fb2d7495290`
Grouped report: `Docs/researches/groups/group-000165-0fb2d7495290_research.md`

## `sources/binutils-gdb/binutils/windres.h`
Purpose: umbrella internal header for `windres`. Key symbols: reader/writer APIs (`read_rc_file`, `write_coff_file`, etc.), resource-tree manipulation functions, parser/lexer hooks, and exported helpers for binary conversion, ID handling, allocation, and pretty-printing. Integration/deps: includes `winduni.h` and `windint.h`, making it the shared interface layer across RC/RES/COFF resource modules. Risks/study: broad header surface implies strong coupling; many modules can depend on the same globals and helper contracts.
