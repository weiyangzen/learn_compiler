# Research: sources/binutils-gdb/gdb/features/rs6000/power-altivec.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/power-altivec.xml`
Defines POWER/PowerPC AltiVec state: typed vector aliases, `vec128` union, 32 `vr*` registers, `vscr`, and `vrsave`. It integrates as the vector extension layered atop core/FPU features. Risk/study point: the union intentionally exposes raw `uint128` and typed lane views, so debugger formatting must preserve exact underlying bytes across reinterpretations.
