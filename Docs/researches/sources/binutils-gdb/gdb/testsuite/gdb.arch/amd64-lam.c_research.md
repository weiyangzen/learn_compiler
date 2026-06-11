# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-lam.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-lam.c`
Exercises Intel Linear Address Masking setup and tagged pointers. `main` enables tagged addressing with `syscall(SYS_arch_prctl, ARCH_ENABLE_TAGGED_ADDR, 6)`, creates `pi_tagged` by setting bit 60, then alternates writes through tagged and untagged pointers around a breakpoint comment. Dependencies are Linux `arch_prctl`, `<asm/prctl.h>`, and `assert_perror(errno)`. Integration role is validating that GDB understands tagged user pointers when LAM is enabled. Study point: comments say “LAM 57” while the bit manipulation uses bit 60, so the exact architectural interpretation matters.
