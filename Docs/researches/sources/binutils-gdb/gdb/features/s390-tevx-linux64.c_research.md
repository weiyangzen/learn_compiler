# Research: sources/binutils-gdb/gdb/features/s390-tevx-linux64.c

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390-tevx-linux64.c`
Generated 31-bit-on-z/Architecture Linux target with both TDB and vector extensions. It combines the TE register set with the complex `org.gnu.gdb.s390.vx` feature, including vector type definitions and mixed 64/128-bit vector registers (`v0l`-`v15l`, `v16`-`v31`). Integration role is a richer machine-state contract for advanced S/390 targets. Risk is substantial around vector register modeling: lower-half-only naming for `v0l`-`v15l` is nonobvious and must match remote protocol expectations.
