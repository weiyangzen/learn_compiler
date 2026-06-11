# Research: sources/binutils-gdb/gdb/xtensa-tdep.c

Source group: `group-000404-a8c5d4fcb345`
Grouped report: `Docs/researches/groups/group-000404-a8c5d4fcb345_research.md`

## `sources/binutils-gdb/gdb/xtensa-tdep.c`
- Purpose: main Xtensa architecture backend for GDB. It defines register typing/naming, pseudo-register semantics, frame unwinding for both windowed and Call0 ABIs, return-value rules, dummy calls, breakpoints, prologue skipping, and core-file regset support.
- Important symbols: register helpers `windowing_enabled`, `arreg_number`, `areg_number`; pseudo-register paths `xtensa_pseudo_register_read`/`write`; masked-register assembly helpers `xtensa_register_read_masked`/`write_masked`; frame machinery `xtensa_frame_cache`, `call0_analyze_prologue`, `call0_frame_cache`, `xtensa_window_interrupt_frame_cache`; ABI hooks `xtensa_return_value`, `xtensa_push_dummy_call`, `xtensa_skip_prologue`; arch init `xtensa_gdbarch_init`.
- Dependencies: GDB frame/unwind/dwarf2/gdbarch subsystems, Xtensa ISA decode library (`xtensa-isa.h`), generated Xtensa config/register map, SVR4 solib ops, and ELF gregset definitions.
- Integration role: this is the central Xtensa port. Linux-specific files layer on top of it, while native/core-file paths reuse its register numbering and unwind logic.
- Risks: much of the unwind logic is heuristic and instruction-decoder-driven; windowed interrupt handling simulates target code and mutates live registers during analysis; several behaviors depend on compile-time Xtensa config macros and hardcoded special-register numbers; unsupported or unusual prologues fall back to warnings and partial backtraces.
- Study notes: this file effectively contains two unwind engines, one for Call0 and one for windowed ABI. The duplication of gregset mapping here and in `xtensa-linux-nat.c` is intentional but worth comparing when tracing register bugs.
