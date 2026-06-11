# Research: sources/binutils-gdb/gdb/z80-tdep.c

Source group: `group-000404-a8c5d4fcb345`
Grouped report: `Docs/researches/groups/group-000404-a8c5d4fcb345_research.md`

## `sources/binutils-gdb/gdb/z80-tdep.c`
- Purpose: Z80/eZ80 target backend. It sets register metadata, SDCC-oriented prologue analysis, frame unwinding, return-value conventions, software single-step, breakpoint encoding, overlay-table support, and instruction classification.
- Important symbols: `z80_gdbarch_tdep`, `z80_scan_prologue`, `z80_frame_unwind_cache`, `z80_skip_prologue`, `z80_return_value`, `z80_breakpoint_kind_from_pc`, `z80_software_single_step`, overlay helpers `z80_read_overlay_region_table`/`z80_overlay_update`, opcode tables, and `z80_get_insn_info`.
- Dependencies: GDB frame/arch APIs, target descriptions from `features/z80.c`, minimal symbols such as `__sdcc_enter_ix`, `_break_handler`, `_novly_regions`, `_ovly_region_table`, and target memory reads.
- Integration role: architecture-specific runtime for classic Z80 and eZ80 variants, including ADL-mode address sizing and disassembly-driven control-flow reasoning.
- Risks: prologue recognition is heuristic and tuned to specific compiler idioms; single-step logic has an explicit TODO for MADL; static caches like breakpoint handler address and overlay tables are process-global; breakpoint fallback to `CALL` is noted as dangerous.
- Study notes: the instruction tables plus `z80_get_insn_info` form a compact prefix decoder reused by stepping, unwind heuristics, and `insn_is_*` predicates.
