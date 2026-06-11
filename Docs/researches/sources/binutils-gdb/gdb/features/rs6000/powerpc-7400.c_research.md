# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-7400.c

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-7400.c`
Generated 32-bit PowerPC 7400 description with AltiVec; it builds core, FPU, OEA, and `org.gnu.gdb.power.altivec`, including vector helper types (`v4f`, `v4i32`, `v8i16`, `v16i8`) and union `vec128`. Important symbols are `vr0`-`vr31`, `vscr`, and `vrsave` at regnums 119-152 after OEA state. It integrates as a full 7400/G4 layout; risk is high sensitivity to vector type naming and reg ordering because the generated type system and register bank must match GDB’s pretty-printing and remote protocol expectations.
