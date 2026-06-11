# Research: sources/binutils-gdb/gold/testsuite/x86_64_indirect_call_to_direct.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/x86_64_indirect_call_to_direct.sh`
- Purpose: checks GOT-indirect call/jump relaxation to direct call/jump when target is known.
- Deps/role: greps disassembly for `call <foo>` and `jmp <foo>` in separate outputs. Risk/study: only positive matches; assumes absence of GOT-indirect form follows.
