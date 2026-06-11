# Research: sources/binutils-gdb/ld/testsuite/ld-undefined/require-defined.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-undefined/require-defined.s`
Simple file defining `_start` and `bar` in separate text sections. Purpose is likely to pair with linker options like `--require-defined` to check that only named defined symbols satisfy requirements. Integration is mostly symbol presence and section layout. Study note: `bar` being in `.text.1` lets tests cover non-primary text sections too.
