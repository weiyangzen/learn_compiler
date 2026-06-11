# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/i686-tailcall.S

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/i686-tailcall.S`
Smaller 32-bit tail-call fixture where `foo` tail-jumps to `bar`. Like the previous file, the important content is not the machine code alone but the GNU call-site/tail-call DWARF used by btrace. Study note: compare this to the “only” variant to see single-hop vs multi-hop tail-call modeling.
