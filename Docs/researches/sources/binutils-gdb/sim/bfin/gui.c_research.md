# Research: sources/binutils-gdb/sim/bfin/gui.c

Source group: `group-000597-142fb4819ee4`
Grouped report: `Docs/researches/groups/group-000597-142fb4819ee4_research.md`

## `sources/binutils-gdb/sim/bfin/gui.c`
- Purpose: SDL-backed framebuffer helper for simulator peripherals that want to display pixel streams.
- Important symbols: `bfin_gui_sdl_setup()` lazily `dlopen`s SDL and resolves symbols at runtime; `bfin_gui_setup()` creates/destroys window state; `SDL_ConvertBlitLineFrom()` converts one source scanline into the window surface; `bfin_gui_color()`, `bfin_gui_color_format()`, and `bfin_gui_color_depth()` map string/enum color formats.
- Dependencies: optional SDL 1 or SDL 2, optional `dlfcn`, `libiberty` allocation helpers, and the public interface in `gui.h`.
- Integration role: isolates GUI support from the rest of the simulator and avoids a hard link dependency on SDL by late binding.
- Risks: header/implementation argument order for `bfin_gui_setup` differs (`width,height` here vs `height,width` in `gui.h`); SDL2 path allocates pixel formats via `SDL_AllocFormat` without visible frees; teardown calls `SDL_Quit` but does not explicitly destroy the SDL2 window; no event pump is present, so window responsiveness depends on SDL surface behavior.
- Study notes: pixel conversion assumes packed RGB/BGR source bytes and writes one display line per update, throttled by a fixed `throttle_limit` of `0xf`.
