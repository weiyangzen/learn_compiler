# Research: sources/binutils-gdb/gdb/testsuite/gdb.linespec/body.h

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.linespec/body.h`
Header intended for textual inclusion inside a function body; it contains only a comment marker and `return x;`. Its role is testing source-body inclusion and breakpoint placement inside included text; the risk is obvious: it is not a standalone header and only makes sense in a very specific lexical context.
