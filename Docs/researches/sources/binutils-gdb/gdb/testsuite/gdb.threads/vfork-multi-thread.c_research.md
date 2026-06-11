# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/vfork-multi-thread.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/vfork-multi-thread.c`
Purpose: reproduces a breakpoint-loss window around `vfork` in a non-main thread while the main thread is still runnable. Important symbols: volatile `release_vfork`, `release_main`, `vforker`, `should_break_here`. Dependencies/role: `pthread`, `vfork`, `waitpid`; comments document the exact GDB bug model around breakpoint removal/reinsertion in the shared address-space window. Risks/study notes: synchronization is intentionally simple spinning on volatile ints to preserve debugger-visible states.
