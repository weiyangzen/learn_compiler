# Research: sources/binutils-gdb/gdb/s390-tdep.c

Source group: `group-000352-56abfb9a5d5b`
Grouped report: `Docs/researches/groups/group-000352-56abfb9a5d5b_research.md`

## `sources/binutils-gdb/gdb/s390-tdep.c`
- Purpose: the main S/390 and zSeries GDB target-dependent implementation. It wires the architecture into `gdbarch`, handles register layout and pseudo-registers, instruction decoding, prologue analysis, frame unwinding, dummy calls, displaced stepping, record/replay effects, target descriptions, and a small selftest.
- Important symbols:
  - Instruction decoding helpers: `s390_readinstruction`, `is_ri`, `is_ril`, `is_rr`, `is_rre`, `is_rs`, `is_rsy`, `is_rx`, `is_rxy`.
  - Stepping/recording: `s390_is_partial_instruction`, `s390_software_single_step`, `s390_displaced_step_copy_insn`, `s390_displaced_step_fixup`, `s390_process_record`.
  - Prologue/unwind state: `s390_prologue_data`, `s390_analyze_prologue`, `s390_skip_prologue`, `s390_unwind_cache`, `s390_frame_unwind_cache`, `s390_backchain_frame_unwind_cache`.
  - ABI/call support: `s390_handle_arg`, `s390_push_dummy_call`, `s390_return_value`, `s390_get_return_buf_addr`.
  - Register model: `s390_dwarf_reg_to_regnum`, `s390_pseudo_register_read/write`, `s390_pseudo_register_name/type`, `s390_register_call_saved`.
  - Arch init: `s390_tdesc_valid`, `s390_gdbarch_tdep_alloc`, `s390_gdbarch_init`, `INIT_GDB_FILE (s390_tdep)`.
- Dependencies and configuration:
  - Heavy use of GDB core subsystems: `gdbarch`, `regcache`, DWARF frame/loc, `trad-frame`, `frame-base`, `target-descriptions`, `record-full`, `linux-tdep`, and inferior/target memory access.
  - Pulls in generated target descriptions from `features/s390-linux32.c` and `features/s390x-linux64.c`.
  - Behavior depends on ABI (`ABI_LINUX_S390` vs `ABI_LINUX_ZSERIES`), machine width (`bfd_mach_s390_31` / `bfd_mach_s390_64`), vector ABI ELF attribute, and optional tdesc features like upper GPR halves, vector registers, TDB, GS, Linux extension registers.
- Integration role:
  - This is the architecture plug-in for GDB’s S/390 backend. `s390_gdbarch_init` registers almost every architecture hook: breakpoints, prologue skipping, unwinding, pseudo-registers, dummy calls, return-value ABI, SystemTap parsing, disassembler options, and process record support.
  - It bridges external register descriptions into stable GDB register numbers and then layers pseudo registers such as `pc`, `cc`, full 64-bit GPRs, and combined vector registers on top.
  - Frame recovery combines three strategies: DWARF CFI, prologue simulation, and a backchain fallback.
- Risks and edge cases:
  - `s390_process_record` is a very large manual instruction-effects table. Coverage gaps fall to `UNKNOWN_OP`, which degrades record/replay. Any ISA extension requires careful updates here.
  - Prologue analysis is intentionally optimistic: unknown instructions are ignored rather than poisoning tracked state. This helps common compiler output but can mis-unwind unusual hand-written or newer prologues.
  - Displaced stepping rewrites PC-relative RIL instructions only when offsets fit 32-bit signed range; shared-library distance can force fallback.
  - Multiple places bifurcate 31-bit vs 64-bit semantics, plus “32-on-64” upper/lower GPR handling. Bugs here would surface as wrong register views or ABI mismatches.
  - Pseudo-register composition for vectors and split GPRs depends on exact target-description feature presence and numbering.
- Study notes:
  - Read this in layers: `s390_gdbarch_init` first, then register/pseudo-register code, then prologue/unwind code, then dummy-call/return ABI, then `s390_process_record`.
  - The header opcode constants are used only by the lightweight decoders and prologue/displaced-step logic; the record/replay engine mostly decodes raw bytes directly.
  - The selftest at the end is minimal and only validates one disassembly path, so most behavior is effectively verified elsewhere.
