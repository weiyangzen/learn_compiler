# Research: sources/binutils-gdb/gdb/testsuite/gdb.rocm/precise-memory.cpp

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/precise-memory.cpp`
Low-level precise-memory test using inline AMDGCN asm to load from address 0 and then execute `s_nop 0`, with comments explaining expected fault attribution with and without precise memory. The important detail is the raw `s_mov_b64`/`s_load_dword` sequence rather than any C++ logic.
