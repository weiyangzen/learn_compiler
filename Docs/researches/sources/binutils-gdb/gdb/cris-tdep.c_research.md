# Research: sources/binutils-gdb/gdb/cris-tdep.c

Source group: `group-000294-fb11f7054b9a`
Grouped report: `Docs/researches/groups/group-000294-fb11f7054b9a_research.md`

## `sources/binutils-gdb/gdb/cris-tdep.c`
Purpose: CRIS target backend for GDB. It builds the `gdbarch` for CRISv10/CRISv32, defines register numbering/naming/types, unwinding, ABI call/return handling, software breakpoints, core-file regset decoding, signal trampoline handling, prologue scanning, and CRISv10 software single-step emulation.

Important symbols/configuration:
- `enum cris_regnums`, `enum cris_num_regs`: canonical register layout, including CRISv32 pseudo-PC/support regs.
- User-tunable globals: `usr_cmd_cris_version`, `usr_cmd_cris_mode`, `usr_cmd_cris_dwarf2_cfi`; exposed via `set cris-version`, `set cris-mode`, `set cris-dwarf2-cfi`.
- `cris_gdbarch_init`: central architecture factory; branches hard on CRIS version and mode to install version-specific hooks.
- Unwinding: `cris_unwind_cache`, `cris_frame_unwind_cache`, `cris_sigtramp_frame_unwind_cache`, `cris_scan_prologue`, `crisv32_scan_prologue`.
- ABI calls: `cris_push_dummy_call`, `cris_return_value`, `cris_extract_return_value`, `cris_store_return_value`.
- Single-step machinery for CRISv10: `inst_env_type`, `find_step_target`, many opcode simulators dispatched by `cris_gdb_func`.
- Core-file regset support: `cris_supply_gregset`, `cris_iterate_over_regset_sections`.

Dependencies/integration:
- Heavy GDB frame/gdbarch APIs: `frame-unwind`, `trad-frame`, `dwarf2/frame`, `regcache`, `regset`, `osabi`.
- CRIS ISA metadata from `opcode/cris.h` and special-register descriptions via external `cris_spec_regs[]`.
- Linux signal trampoline decoding depends on exact kernel `sigcontext`/`ucontext` layouts hardcoded in `cris_sigcontext_addr`.
- Registers OSABI hooks via `gdbarch_init_osabi`; installs custom unwinders before/after DWARF depending on settings.

Risks:
- Prologue scanning is explicitly brittle and GCC-pattern-specific; comments note it breaks on minor compiler changes.
- Multiple FIXME comments around delay slots and saved PC reconstruction, especially CRISv32 signal frames.
- Signal-frame offsets are magic constants tied to Linux kernel structs.
- Single-step emulation is extensive handwritten instruction semantics; easy to desync from ISA evolution.
- Version/mode selection can be forced by user commands, so bad settings can mis-shape the whole arch model.

Study notes:
- Read `cris_gdbarch_init` first to see the overall feature matrix.
- Then trace unwind flow: normal frame (`cris_scan_prologue`) vs signal trampoline (`cris_sigtramp_*`).
- For execution semantics, focus on `find_step_target` plus opcode helpers rather than every tiny helper in isolation.
