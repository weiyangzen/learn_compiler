# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/local-static.c

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/local-static.c`
Purpose: local-static-variable testcase across free functions, inline functions, methods, cv-qualified methods, and templates, shared between C and C++. Symbols/deps: macro `DEF_STATICS`, keepalive helpers, optional C++ classes `S` and `S2<T>`, and repeated calls in `main()`. Role/risks/notes: macro repetition is deliberate so each scope gets distinct local statics.
