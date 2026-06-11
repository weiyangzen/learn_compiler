# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/got-hidden64.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/got-hidden64.s`
64-bit version of `got-hidden32.s`, identical except it uses `ldx` for the GOT entry. Purpose and integration are the same for 64-bit SPARC. Risk/study: pointer-width change is the only code-visible semantic delta.
