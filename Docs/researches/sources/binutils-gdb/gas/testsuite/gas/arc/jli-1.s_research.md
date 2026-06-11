# Research: sources/binutils-gdb/gas/testsuite/gas/arc/jli-1.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/jli-1.s`
Purpose: JLI relocation and special section layout test. Important symbols/config: `.cpu em4`, `jli_s __jli.foo`, `.jlitab,"axG",...,comdat`, weak symbol `__jli.foo`, branch to `@foo`. Dependencies: ARC JLI relocations (`R_ARC_JLI_SECTOFF`), comdat/group section support. Integration role: verifies assembler emits JLI table references and section flags correctly. Risks/study: ABI/tooling-relevant because section naming/COMDAT semantics matter to linker.
