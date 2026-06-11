## `sources/binutils-gdb/gas/config/tc-tic6x.c`

Purpose: TI C6X GAS backend implementation. It owns target option parsing, pseudo-ops, operand parsing, opcode selection/encoding, relocation creation/application, section alignment behavior, and DWARF/ABI unwind table generation for C6X ELF.

- Important symbols/config:
  - Global target state: `tic6x_arch_enable`, `tic6x_features`, `tic6x_arch_attribute`, `tic6x_num_registers`, `tic6x_predicate_a0`, `tic6x_can_cross_fp_boundary`, `tic6x_compact_insns`, `tic6x_generate_rela`, `tic6x_dsbt`, `tic6x_pid`, `tic6x_pic`.
  - CLI handling: `md_parse_option`, `md_show_usage`, `tic6x_after_parse_args`; `.arch` shares the same architecture-selection path via `tic6x_use_arch`.
  - Pseudo-ops: `.arch`, `.c6xabi_attribute`, `.nocmp`, `.scomm`, `.ehtype`, unwind directives `.endp`, `.handlerdata`, `.personalityindex`, `.personality`, `.cantunwind`.
  - Instruction parsing/encoding pipeline: `tic6x_parse_operand`, `tic6x_operand_matches_form`, `tic6x_try_encode`, `md_assemble`.
  - Relocation/operator support: `tic6x_parse_name` recognizes `$DSBT_INDEX`, `$GOT`, `$DPR_*`, `$PCR_OFFSET`; `tic6x_fix_new_exp`, `md_apply_fix`, `tc_gen_reloc` map expressions to C6000 relocation types.
  - Unwind generation: `tic6x_cfi_startproc`, `tic6x_cfi_endproc`, `tic6x_output_unwinding`, `tic6x_output_exidx_entry`.

- Dependencies:
  - GAS core APIs from `as.h`, fragment/fixup APIs, expression parser, pseudo-op machinery.
  - DWARF CFI helpers from `dwarf2dbg.h` and `dw2gencfi.h`.
  - C6X ISA/ABI metadata from `opcode/tic6x.h`, `elf/tic6x.h`, `elf32-tic6x.h`.
  - BFD relocation/section APIs for arch selection, section flags, ELF attributes, and emitted relocations.

- Integration role:
  - This is the executable backend logic behind `tc-tic6x.h` hooks.
  - It stores per-segment state in `seg_info(...)->tc_segment_info_data` for execute packets, labels, SPLOOP tracking, SPMASK state, and unwind bookkeeping.
  - `md_finish` performs a whole-section pass (`tic6x_adjust_section`) to retrofit alignment by inserting parallel NOPs, then converts machine-dependent frags to standard ones.

- Risks:
  - Many invariants use `abort()`, so opcode-table/format mismatches or unexpected operand forms become hard failures, not recoverable diagnostics.
  - Alignment/NOP insertion is subtle and whole-section stateful; incorrect assumptions about code-only sections or fetch-packet boundaries could silently change scheduling/layout.
  - Relocation behavior depends on `fix_adda`, RELA-vs-REL mode, and custom PCR subtraction semantics; easy area for off-by-shift/addend bugs.
  - Unwind synthesis from CFI only handles recognized frame layouts; unusual epilogues or unsupported CFA instructions emit errors.

- Study notes:
  - Read `md_assemble` first; it shows the end-to-end assembler flow for one instruction.
  - Pair `tic6x_parse_operand` with `tic6x_operand_matches_form` and `tic6x_try_encode` to understand syntax vs semantic matching vs bit encoding.
  - For exception handling, follow `tic6x_cfi_endproc -> tic6x_output_unwinding -> tic6x_output_exidx_entry`.

## `sources/binutils-gdb/gas/config/tc-tic6x.h`

Purpose: C6X target glue header wiring this backend into GAS through macros, target constants, per-frag/per-fix/per-segment extensions, and CFI/object-attribute hooks.

- Important symbols/config:
  - Target identity: `TARGET_ARCH bfd_arch_tic6x`, `TARGET_FORMAT` conditional on `target_big_endian`.
  - Parsing behavior: `DOUBLEBAR_PARALLEL`, `TC_PREDICATE_START_CHAR '['`, `TC_KEEP_OPERAND_SPACES 1`.
  - Per-segment state type `tic6x_segment_info_type` tracks execute packet assembly, labels, SPMASK, SPLOOP, unwind pointers, and personality dependency bits.
  - Per-frag state `tic6x_frag_info` distinguishes instruction frags from code-alignment frags and records fetch-packet crossing capability.
  - Per-fix state `tic6x_fix_info` carries `fix_adda` and PCR subtraction symbol `fix_subsy`.
  - Unwind state struct `tic6x_unwind_info` mirrors the state consumed/produced in `tc-tic6x.c`.

- Dependencies:
  - Includes `opcode/tic6x.h` and relies on GAS types like `fragS`, `fix`, `expressionS`, `segT`, `subsegT`, `symbolS`.

- Integration role:
  - Binds GAS hooks such as `md_after_parse_args`, `md_cleanup`, `md_do_align`, `md_finish`, `md_parse_name`, `tc_fix_adjustable`, `tc_frob_label`, `tc_unrecognized_line`, and CFI entrypoints to C6X implementations.
  - Enables Object Attributes v1 via `TC_OBJ_ATTR_v1`.
  - Declares `.cfi_*` support and C6X-specific DWARF defaults like `DWARF2_DEFAULT_RETURN_COLUMN` and `DWARF2_CIE_DATA_ALIGNMENT`.

- Risks:
  - Header and implementation must stay tightly synchronized, especially `TIC6X_NUM_UNWIND_REGS` and struct layouts used through GAS macros.
  - Macro-driven hook registration means small signature mismatches can break backend behavior in non-obvious ways.

- Study notes:
  - This file is the compact map of which GAS extension points the C6X backend actually overrides.
  - The segment/fix/frag structs are the key to understanding where backend state lives across assembly passes.

## `sources/binutils-gdb/gas/config/tc-tilegx.c`

Purpose: TILE-Gx GAS backend. It handles option parsing for 32/64-bit and endianness, register/operator parsing, instruction bundle formation, operand encoding, relocation setup/application, alignment filling, and minimal DWARF CFI integration.

- Important symbols/config:
  - Output mode: `tilegx_arch_size`, `tilegx_target_format`, `target_big_endian`, `tilegx_cie_data_alignment`.
  - Expression operators: `O_hw0..O_hw3`, `_last`, `_got`, `_tls_*`, `_plt`, and helper `special_operator_hash`.
  - Bundle assembly state: `inside_bundle`, `current_bundle[]`, `current_bundle_index`, `bundle_templates[]`.
  - Register-policy toggles: `require_canonical_reg_names`, `allow_suspicious_bundles`, plus `main_reg_hash` with canonical/noncanonical flag encoding.
  - Core assembly functions: `parse_operands`, `emit_tilegx_instruction`, `tilegx_flush_bundle`, `md_assemble`, `md_apply_fix`.

- Dependencies:
  - GAS core, frag/fix APIs, and DWARF helpers.
  - TILE-Gx ELF and opcode descriptions from `elf/tilegx.h` and `opcode/tilegx.h`.
  - Hash-table helpers for mnemonic/register/operator lookup.

- Integration role:
  - Converts textual instructions into fixed-size 8-byte bundles, selecting legal pipeline templates and inserting `fnop`/`nop` padding when required.
  - Emits relocations for operand expressions that cannot be resolved immediately, including many TLS/GOT/PLT forms.
  - Uses `tc_fix_data` to stash a pointer to the exact `tilegx_operand`, letting `md_apply_fix` write bits back into already-emitted bundles.

- Risks:
  - Bundling legality is partly policy-controlled; `.allow_suspicious_bundles` suppresses hazards that otherwise protect against undefined or dangerous dual writes.
  - Operator handling uses a wrapper-symbol hack (`X_md`) to preserve subexpressions through parsing; fragile if expression internals change.
  - `insert_operand` range checks after right-shifting; relocation semantics and signedness must stay aligned with opcode metadata.
  - `tilegx_fix_adjustable` forbids section-symbol rewriting for globals/weak symbols, so relocation behavior differs from simpler backends.

- Study notes:
  - Start with `tilegx_flush_bundle`; it centralizes packet-template selection, hazard checks, emission, and DWARF stepping.
  - Compare `tilegx_parse_name`, `emit_tilegx_instruction`, and `md_apply_fix` to see the full lifecycle of special operators like `hw0()` and TLS forms.
  - `tilegx_handle_align` shows alignment is expressed in whole bundles, with NOP bundles used as fill.

## `sources/binutils-gdb/gas/config/tc-tilegx.h`

Purpose: Header-level integration for the TILE-Gx backend, defining GAS hook bindings, target format selection, alignment handling, fix payload type, and CFI defaults.

- Important symbols/config:
  - Target identity: `TARGET_ARCH bfd_arch_tilegx`, `TARGET_FORMAT tilegx_target_format()`.
  - Instruction granularity: `DWARF2_LINE_MIN_INSN_LENGTH 8`, `MAX_MEM_FOR_RS_ALIGN_CODE` sized around bundle length.
  - Fix payload: `TC_FIX_TYPE const struct tilegx_operand *`, allowing fixups to know which operand bitfield to rewrite.
  - Hook bindings for `HANDLE_ALIGN`, `TC_CONS_FIX_NEW`, `md_parse_name`, `tc_fix_adjustable`, `tc_unrecognized_line`, and CFI helpers.
  - `DIFF_EXPR_OK` enables section-relative differences to become PC-relative relocs.

- Dependencies:
  - Includes `opcode/tilegx.h`; relies on GAS core macro protocol and the runtime `tilegx_cie_data_alignment` variable.

- Integration role:
  - Declares that TILE-Gx has no machine-dependent relaxation phase here: `md_convert_frag` and `md_estimate_size_before_relax` are fatal if reached.
  - Connects alignment filling to `tilegx_handle_align` rather than generic byte fill.
  - Supplies DWARF defaults: return column 55, CFA setup hook, dynamic CIE data alignment.

- Risks:
  - The fix-data contract assumes the backend always stores either an operand pointer or `NULL`; misuse would corrupt `md_apply_fix`.
  - Because `md_section_align(seg,size)` is identity, alignment correctness depends on explicit bundle/alignment handling elsewhere.

- Study notes:
  - This file is short but important: it reveals TILE-Gx relies on eager emission plus post-hoc fix writing, not relaxation-driven instruction resizing.

## `sources/binutils-gdb/gas/config/tc-tilepro.c`

Purpose: TILEPro GAS backend. It closely parallels TILE-Gx but targets TILEPro opcode/relocation sets and always emits 32-bit ELF TILEPro bundles.

- Important symbols/config:
  - Expression operators: `O_lo16`, `O_hi16`, `O_ha16`, GOT/PLT/TLS variants, with dispatch via `special_operator_hash`.
  - Bundle assembly state mirrors TILE-Gx: `inside_bundle`, `current_bundle[]`, `bundle_templates[]`, canonical register enforcement, suspicious-bundle policy.
  - Core routines: `tilepro_parse_name`, `parse_reg_expression`, `parse_operands`, `emit_tilepro_instruction`, `tilepro_flush_bundle`, `md_apply_fix`.
  - Immediate transformation helper `apply_special_operator` implements low/high/adjusted-high 16-bit extraction.

- Dependencies:
  - GAS core plus DWARF support.
  - TILEPro metadata from `elf/tilepro.h` and `opcode/tilepro.h`.
  - Hash tables for opcodes, SPRs, and registers.

- Integration role:
  - Parses singleton instructions or `{ ... }` bundles, chooses compatible X/Y pipelines, injects `fnop`/`nop`, and writes 8-byte emitted bundles as two 32-bit little-endian words.
  - Creates fixups for unresolved immediates and symbolic operators, using operand descriptors in `tc_fix_data` exactly like TILE-Gx.
  - Marks TLS symbols thread-local when TLS relocations are encountered.

- Risks:
  - Same wrapper-expression `X_md` hack as TILE-Gx.
  - Bundle legality and dual-write checks are easy to bypass with `.allow_suspicious_bundles`, so assembler output can intentionally encode architecturally dubious packets.
  - PC-relative relocation retagging in `md_apply_fix` is extensive and table-driven by switch; omissions would silently misencode relocs.
  - `tilepro_cons_fix_new` falls back to generic relocation sizing; misuse of special operators on non-2-byte data only produces diagnostics, not structural prevention.

- Study notes:
  - The code is structurally very similar to `tc-tilegx.c`; differences worth tracking are relocation enums, special operators (`lo16/hi16/ha16` vs `hw*`), and target-format simplifications.
  - `tilepro_flush_bundle` and `emit_tilepro_instruction` are the best entry points for understanding the assembler’s core execution model.

## `sources/binutils-gdb/gas/config/tc-tilepro.h`

Purpose: TILEPro GAS backend header defining target constants, hook macros, fix payload type, alignment handling, and DWARF defaults.

- Important symbols/config:
  - Fixed target identity: `TARGET_ARCH bfd_arch_tilepro`, `TARGET_FORMAT "elf32-tilepro"`, `TARGET_BYTES_BIG_ENDIAN 0`.
  - Uses `md_number_to_chars number_to_chars_littleendian`, reflecting fixed little-endian output in this header.
  - Fix payload type: `TC_FIX_TYPE const struct tilepro_operand *`.
  - Hook bindings: `HANDLE_ALIGN`, `TC_CONS_FIX_NEW`, `md_parse_name`, `tc_fix_adjustable`, `tc_unrecognized_line`, CFI registration helpers.
  - DWARF settings: return column 55, `DWARF2_CIE_DATA_ALIGNMENT (-4)`, instruction length 8.

- Dependencies:
  - Includes `opcode/tilepro.h` and depends on GAS hook macros/types.

- Integration role:
  - Like TILE-Gx, declares no machine-dependent relax/convert pass support here; unexpected calls are fatal.
  - Delegates alignment filler generation to `tilepro_handle_align`.
  - Connects CFI initialization and register-name translation to TILEPro backend functions.

- Risks:
  - Hardcoded little-endian and ELF32 assumptions here must match the rest of the backend; there is no runtime target-format switch like TILE-Gx.
  - Identity `md_section_align` means final section-size alignment is entirely external or explicit.

- Study notes:
  - This header is the concise compatibility layer showing TILEPro is implemented as a fixed-size bundled target with custom fix-data and explicit alignment fill logic.
