# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-vsx32l.c

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-vsx32l.c`
Generated 32-bit PowerPC VSX description with Linux-specific pseudo-registers. Compared with `powerpc-vsx32.c`, it adds the `org.gnu.gdb.power.linux` feature containing `orig_r3` and `trap`, shifting subsequent vector register numbering. This file integrates OS-specific register exposure into the otherwise user-level PowerPC layout. Risk: tooling that assumes the non-Linux numbering will misread vector/VSX registers if it accidentally uses this layout.
