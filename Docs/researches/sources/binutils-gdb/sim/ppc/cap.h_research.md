# Research: sources/binutils-gdb/sim/ppc/cap.h

Source group: `group-000635-96547bab9808`
Grouped report: `Docs/researches/groups/group-000635-96547bab9808_research.md`

## `sources/binutils-gdb/sim/ppc/cap.h`
Public interface for the capability database used by the PPC simulator. It forward-declares opaque `cap` and exports the handle/pointer conversion API with `INLINE_CAP` linkage decoration. Integration-wise, this separates modules that need stable small integer references from modules that hold internal object pointers. The study note is that semantics come entirely from `cap.c`; the header just fixes the API surface and the use of `signed_cell` as the external handle type.
