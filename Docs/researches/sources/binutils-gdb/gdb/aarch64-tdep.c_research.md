# Research: sources/binutils-gdb/gdb/aarch64-tdep.c

Source group: `group-000274-b2938495464f`
Grouped report: `Docs/researches/groups/group-000274-b2938495464f_research.md`

## `sources/binutils-gdb/gdb/aarch64-tdep.c`
- Purpose: this is the main AArch64 `gdbarch` implementation for GDB. It wires register naming, prologue analysis/unwinding, ABI call/return marshalling, pseudo-register handling, SVE/SME/PAUTH/MTE/GCS support, displaced stepping, target-description synthesis, and process record/replay.
- Important symbols:
  - Register metadata: `aarch64_*_register_names`, `aarch64_register_aliases`, `tdesc_aarch64_map`.
  - Frame/unwind: `aarch64_prologue_cache`, `aarch64_analyze_prologue`, `aarch64_scan_prologue`, `aarch64_prologue_prev_register`, `aarch64_stub_unwind`, `aarch64_dwarf2_frame_init_reg`.
  - ABI/calls: `aapcs_is_vfp_call_or_return_candidate*`, `aarch64_call_info`, `pass_in_x`, `pass_in_v`, `pass_on_stack`, `aarch64_push_dummy_call`, `aarch64_return_value`.
  - Feature handling: `aarch64_frame_unmask_lr`, `aarch64_remove_non_address_bits`, `aarch64_mte_*`, `aarch64_features_from_target_desc`, `aarch64_read_description`.
  - Pseudo-registers: `aarch64_pseudo_register_name/type/read/write`, SME helpers `aarch64_za_decode_pseudos`, `aarch64_za_offsets_from_regnum`, tile/tile-slice type/name builders.
  - Execution control: `aarch64_software_single_step`, displaced-step visitor callbacks, `aarch64_displaced_step_copy_insn/fixup`.
  - Record/replay: `aarch64_process_record`, decode helpers like `aarch64_record_load_store`, `aarch64_record_branch_except_sys`.
- Dependencies and integration:
  - Deeply tied to GDB internals: `frame`, `trad-frame`, `dwarf2/frame`, `regcache`, `target-descriptions`, `record-full`, `user-regs`, `gdbarch`.
  - Uses opcode/decoder support from `opcode/aarch64.h` and `arch/aarch64-insn.h`.
  - `INIT_GDB_FILE (aarch64_tdep)` registers the architecture, debug command, and selftests, so this file is the central AArch64 backend entrypoint.
- Risks:
  - Heavy reliance on hard-coded instruction-pattern recognition and register ordering; comments explicitly require contiguous numbering and specific base constants.
  - Multiple feature cross-products (SVE, SME, SME2, PAUTH, MTE, TLS, GCS, FPMR) make initialization and pseudo-register numbering easy to regress.
  - Prologue analysis uses conservative heuristics and magic bounds like `pc + 128`; unusual compiler output may degrade unwinding.
  - SME tile/tile-slice indexing uses dense arithmetic (`log2`, `sqrt`, stride math); off-by-one or size mismatches would corrupt pseudo-register views.
  - Record/replay support is partial; many paths return `AARCH64_RECORD_UNSUPPORTED` or `UNKNOWN`.
- Study notes:
  - Best reading path: `aarch64_gdbarch_init` first, then unwind/prologue path, then call ABI path, then pseudo-register/SME path.
  - The selftests around `aarch64_analyze_prologue_test` are useful executable documentation for expected prologue patterns.
  - `aarch64_features_from_target_desc` and the later `tdesc_use_registers` call explain how static feature discovery becomes concrete register numbering.
