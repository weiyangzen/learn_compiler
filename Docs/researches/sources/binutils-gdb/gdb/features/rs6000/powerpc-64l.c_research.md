# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-64l.c

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-64l.c`
Generated common64 plus Linux-only pseudo-register description; after core and FPU it adds `org.gnu.gdb.power.linux` with `orig_r3` and `trap`, stored in `tdesc_powerpc_64l`. Important details are the Linux regs at numbers 71 and 72, immediately after `fpscr`. Integration role is syscall-aware debugging on Linux/PPC64; risk is that Linux-only reg slots shift later feature numbering in derived layouts.
