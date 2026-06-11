# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/gcore-relro-pie.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/gcore-relro-pie.c`
PIE-oriented crash test with a deliberate null-store in `break_here`. Call chain `main -> bar -> foo -> break_here` gives stack structure for core analysis; integration role is verifying `gcore`/PIE behavior on a crashing inferior. Risk is intentional SIGSEGV.
