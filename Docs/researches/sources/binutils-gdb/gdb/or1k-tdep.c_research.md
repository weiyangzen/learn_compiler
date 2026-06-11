# Research: sources/binutils-gdb/gdb/or1k-tdep.c

Source group: `group-000335-00fc19d11f52`
Grouped report: `Docs/researches/groups/group-000335-00fc19d11f52_research.md`

## `sources/binutils-gdb/gdb/or1k-tdep.c`
Purpose: main OpenRISC architecture backend for GDB: ABI return conventions, breakpoints, delay-slot stepping, prologue analysis, frame unwinding, dummy calls, register layout, target-description validation, and architecture registration. Important symbols: `or1k_gdbarch_tdep`, instruction decoders (`or1k_analyse_inst`, `or1k_analyse_l_addi`, `or1k_analyse_l_sw`), `or1k_return_value`, `or1k_delay_slot_p`, `or1k_software_single_step`, `or1k_skip_prologue`, `or1k_frame_cache`, `or1k_push_dummy_call`, and `or1k_gdbarch_init`. Dependencies/integration: hooks deeply into `gdbarch`, DWARF unwinders, trad-frame unwinding, CGEN instruction descriptions, target descriptions, register cache, and inferior memory access. Risks/study notes: much logic assumes canonical GCC-style prologues and fixed instruction patterns; frame/unwind correctness around mid-prologue PCs and delay slots is delicate; ABI handling for aggregates and multiword scalars is architecture-specific and easy to regress.
