# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/member-ptr.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/member-ptr.cc`
Purpose: comprehensive pointer-to-member testcase, including data members, member functions, virtual dispatch, and multiple inheritance. Symbols/deps: classes `A/B/Padding/Base/Left/Right/Diamond`, typedefs `PMF/PMI`, global/member function pointers, and many casts in `main()`. Role/risks/notes: pointer adjustment and representation are the real targets; several casts are intentionally non-portable.
