# Research: sources/binutils-gdb/gdb/ft32-tdep.c

Source group: `group-000308-9a83e6627b30`
Grouped report: `Docs/researches/groups/group-000308-9a83e6627b30_research.md`

## `sources/binutils-gdb/gdb/ft32-tdep.c`
- Purpose: FT32 target backend for GDB. It defines registers/types, prologue decoding, frame unwinding, return-value handling, address-space semantics, and `gdbarch` initialization.
- Important symbols/configuration: `ft32_frame_cache` tracks frame base/pc/frame size/saved registers/SP and whether a `LINK` established the frame. `RAM_BIAS` models FT32 RAM-vs-flash address spaces. `ft32_fetch_instruction` expands compressed shortcodes using `ft32_decode_shortcode`. `ft32_analyze_prologue` recognizes `PUSH`, calls to helper prologs (`__prolog_$rNN`), and `LINK`.
- Dependencies: uses `opcode/ft32.h` instruction macros, simulator reg numbering from `sim/sim-ft32.h`, GDB frame/gdbarch/value/type APIs, and overlay support (`simple_overlay_update`).
- Integration role: `ft32_gdbarch_init` creates a custom PC type as a function pointer in flash address class, installs register metadata, return-value logic, pointer-to-address conversion, address-class mappings, prologue skipper, breakpoint ops, frame base/unwinders, and overlay updating. `INIT_GDB_FILE` registers it for `bfd_arch_ft32`.
- Risks: prologue analysis assumes specific helper symbol names (`__prolog_$rNN`) and a limited instruction set pattern; stripped binaries or altered codegen reduce unwind quality. `ft32_extract_return_value`/`store_return_value` only model up to 8-byte register returns. Address translation relies on `TYPE_ADDRESS_CLASS_1` and `RAM_BIAS`, so incorrect DWARF address classes could mis-resolve pointers.
- Study notes: the FT32 backend is smaller and more opinionated than FR-V; the main architecture-specific ideas are compressed instruction decoding and the explicit flash/RAM split.
