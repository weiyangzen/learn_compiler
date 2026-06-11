# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-32.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-32.c`
Generated generic 32-bit PowerPC target description with core and FPU features. It sets architecture `powerpc:common`, emits regnums matching classic GDB layout, and stores the result in `tdesc_powerpc_32`. Risk is mostly historical compatibility: many downstream components assume `pc` at `64` and `fpscr` at `70`.
