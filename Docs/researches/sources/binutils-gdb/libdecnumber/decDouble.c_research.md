# Research: sources/binutils-gdb/libdecnumber/decDouble.c

Source group: `group-000519-439e864dd418`
Grouped report: `Docs/researches/groups/group-000519-439e864dd418_research.md`

## `sources/binutils-gdb/libdecnumber/decDouble.c`
- Purpose: instantiates the decimal64 (`decDouble`) implementation by binding generic shared source (`decCommon.c`, `decBasic.c`) through a dense macro layer.
- Important symbols/config: format constants `DECPMAX`, `DECEMIN`, `DECBYTES`, `DECLETS`, `DECQTINY`; wider-format bridge constants `DECWBYTES`, `DECWPMAX`, `DECWBIAS`; API remaps from generic `decFloat*` names to concrete `decDouble*`.
- Dependencies: public headers `decContext.h`, `decDouble.h`; local `decNumberLocal.h`; textually includes `decCommon.c` and `decBasic.c`, so those files provide the real implementations.
- Integration role: template-instantiation mechanism for decimal floating support. The same generic code can target multiple fixed-width decimal formats by changing macro bindings.
- Risks: heavy macro indirection makes debugging and static analysis harder; textual `.c` inclusion means compile environment and macro hygiene are critical; wrong constant mapping would corrupt encoding, range handling, or widening behavior.
- Study notes: this file contains no executable bodies itself; understanding behavior requires following the macro contract expected by `decCommon.c` and `decBasic.c`. The “next-wider format” mapping to `decQuad` shows cross-format conversions are built into the generic layer.
