# Research: sources/binutils-gdb/gdb/alpha-tdep.c

Source group: `group-000277-a31ddcd18806`
Grouped report: `Docs/researches/groups/group-000277-a31ddcd18806_research.md`

## `sources/binutils-gdb/gdb/alpha-tdep.c`
- Purpose: core Alpha architecture support for GDB: register metadata, float/int register-format conversion, call ABI, return-value ABI, prologue skipping, signal/unwind support, software single-step, and architecture initialization.
- Important symbols/configuration:
  - Register model: `alpha_register_names`, `alpha_cannot_fetch_register`, `alpha_cannot_store_register`, `alpha_register_reggroup_p`.
  - Format conversion: `alpha_lds`/`alpha_sts` implement Alpha FP register <-> 32-bit memory conversion; used by `alpha_convert_register_p`, `alpha_register_to_value`, `alpha_value_to_register`.
  - Call/return ABI: `alpha_push_dummy_call`, `alpha_extract_return_value`, `alpha_store_return_value`, `alpha_return_value`.
  - Unwinding: `alpha_sigtramp_frame_unwind`, `alpha_heuristic_frame_unwind`, `alpha_heuristic_proc_start`, `alpha_heuristic_analyze_probing_loop`.
  - Execution control: `alpha_skip_prologue`, `alpha_deal_with_atomic_sequence`, `alpha_next_pc`, `alpha_software_single_step`.
  - Regset helpers: `alpha_supply_int_regs`, `alpha_fill_int_regs`, `alpha_supply_fp_regs`, `alpha_fill_fp_regs`.
- Dependencies: pervasive GDB internals (`gdbarch`, frame/unwind framework, target memory, regcache, DWARF unwinder, target descriptions via `features/alpha.c`), plus OSABI overrides through `alpha_gdbarch_tdep`.
- Integration role: `alpha_gdbarch_init` sets default Alpha machine properties, installs register conversion and call ABI hooks, enables software stepping and breakpoints, then lets OSABI code refine behavior; finally appends signal and heuristic unwinders and default frame base logic.
- Risks:
  - Many heuristics depend on exact instruction encodings and limited scan windows; stripped binaries or compiler variations can degrade backtraces.
  - Return-value handling has explicit unsupported cases for 128-bit long double / complex long double writes.
  - Atomic-sequence stepping assumes short patterns and at most one branch; unusual LL/SC sequences fall back to generic stepping.
  - Signal unwinding depends on OSABI-provided offsets and callbacks being correct.
- Study notes: this file is the architectural center; the Alpha OS-specific files mostly plug into the extension points defined here (`alpha_gdbarch_tdep`, reg helpers, software step, sigtramp unwinder).
