# Research: sources/bpf-next/scripts/genksyms/Makefile

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/genksyms/Makefile`
- Purpose: host-tool build recipe for classic `genksyms`.
- Important configuration: `genksyms-objs := genksyms.o parse.tab.o lex.lex.o`, with extra `-I $(src)` for generated parser/lexer source and an explicit dependency from `lex.lex.o` to `parse.tab.h`.
- Integration role: wires the yacc/flex-based symbol versioning tool into Kbuild.
- Risks/study notes: correctness depends on generated parser artifacts and include-path handling for generated C files.
