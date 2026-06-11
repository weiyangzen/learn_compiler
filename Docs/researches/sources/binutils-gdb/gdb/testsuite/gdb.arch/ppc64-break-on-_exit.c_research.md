# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/ppc64-break-on-_exit.c

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/ppc64-break-on-_exit.c`
Purpose: reduced glibc-derived source for ppc64 `_exit`, keeping the raw syscall/error-handling structure. It loops forever, issuing syscall 234 then syscall 1 via inline register-bound asm, stores TLS `__libc_errno` on error, and ends iterations with `asm(".long 0")`. Integration role is a realistic low-level `_exit` implementation that GDB can breakpoint/step through. Risk/study note: inline asm register assignments and TLS access are the core of the fixture.
