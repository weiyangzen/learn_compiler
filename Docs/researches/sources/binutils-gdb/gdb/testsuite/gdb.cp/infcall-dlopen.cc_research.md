# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/infcall-dlopen.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/infcall-dlopen.cc`
Purpose: inferior-call testcase around `dlopen`/`dlclose`. Symbols/deps: `<dlfcn.h>`, `openlib(const char *)`, and a dummy call from `main()`. Role/risks/notes: `openlib(NULL)` is only there to force code emission; the test is about calling the helper under debugger control.
