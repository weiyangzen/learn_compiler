# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-vp2intersect-inval-bcast.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-vp2intersect-inval-bcast.s`
Negative test for illegal broadcast decorators on `vp2intersectd/q`, using wrong `{1toN}` sizes in AT&T and Intel syntax. `_start` is just a holder; the file’s purpose is enforcing broadcast legality relative to operand element width and vector length. Risk is diagnostic exactness rather than codegen.
