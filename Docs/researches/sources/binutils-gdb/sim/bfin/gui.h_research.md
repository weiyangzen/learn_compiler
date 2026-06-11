# Research: sources/binutils-gdb/sim/bfin/gui.h

Source group: `group-000597-142fb4819ee4`
Grouped report: `Docs/researches/groups/group-000597-142fb4819ee4_research.md`

## `sources/binutils-gdb/sim/bfin/gui.h`
- Purpose: public GUI helper API with compile-time stubs when SDL support is absent.
- Important symbols: `enum gui_color`; `_BFIN_GUI_INLINE` and `_BFIN_GUI_STUB` macros switch between real declarations and static inline no-op implementations.
- Integration role: lets the rest of the simulator call GUI helpers unconditionally while compiling cleanly without SDL.
- Risks: `bfin_gui_setup` is declared as `(state, enabled, height, width, color)` here, but implemented as `(state, enabled, width, height, color)` in `gui.c`; if callers include the header, that mismatch can silently swap dimensions.
- Study notes: the no-SDL stubs return neutral values (`NULL`, `0`, default color), so feature code must tolerate absent GUI support.
