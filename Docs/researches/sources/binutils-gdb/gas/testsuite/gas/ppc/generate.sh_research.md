# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/generate.sh

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/generate.sh`
Purpose: helper script generating PPC test sources from m4 templates. Symbols/config: runs `m4` on `test1elf.asm` and `test1xcoff.asm` for ELF32/64 and XCOFF32. Integration role: ties handwritten templates to generated `.s` fixtures included later in the manifest. Risks/study: XCOFF64 generation is commented out, which may indicate unsupported or unnecessary coverage.
