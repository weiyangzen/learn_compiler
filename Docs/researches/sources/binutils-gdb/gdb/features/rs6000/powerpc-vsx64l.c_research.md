# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-vsx64l.c

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-vsx64l.c`
Generated 64-bit PowerPC VSX description with Linux-only pseudo-registers. Key addition is `org.gnu.gdb.power.linux` with 64-bit `orig_r3` and `trap`, after which AltiVec and VSX numbering continues. Integration role is the Linux-flavored 64-bit PowerPC user-register ABI as seen by GDB. Risk is the same as other `*l` variants: pseudo-register insertion changes downstream numbering and must match remote stubs/kernel interfaces.
