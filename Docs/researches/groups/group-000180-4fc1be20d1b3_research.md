## `sources/binutils-gdb/gas/config/tc-d10v.c`
- Purpose: GAS backend for Mitsubishi D10V, centered on parsing D10V operands and packing short VLIW subinstructions into 32-bit containers while also supporting long forms.
- Important symbols/config: `Optimizing` (`-O`), `flag_warn_suppress_instructionswap`, `flag_allow_gstabs_packing`, `etype` packing state, opcode hash `d10v_hash`, two-entry rotating `FixUps` buffers, and the `AT_WORD_P` / `@word` encoding path.
- Dependencies/integration: relies on `opcode/d10v.h` operand/opcode tables, GAS globals like `input_line_pointer`, frag/fixup APIs, `dwarf2_emit_insn`, and BFD D10V relocation codes. `md_begin`, `md_assemble`, `md_apply_fix`, `tc_gen_reloc`, `d10v_cleanup`, and pseudo-op `.word` are the main GAS hooks.
- Core behavior: `get_operands` handles registers, `@(...)` forms, post-inc/dec, legacy `#` immediates, and `expr@word`. `find_opcode` resolves overloaded mnemonics against operand patterns and fake opcodes. `parallel_ok`, `check_resource_conflict`, `write_1_short`, and `write_2_short` enforce/emit VLIW packing. `md_apply_fix` decodes overloaded operand bits embedded into `fx_r_type` (`2048/1024/4096`) and patches container-relative relocations.
- Risks/study notes: very stateful parser/emitter with global pending instruction state (`prev_opcode`, `etype`, rotating fixup buffers); heavy mutation of `input_line_pointer`; register-vs-symbol ambiguity is repaired late; fake-opcode size selection computes tentative addresses by walking frags, which is brittle; relocation metadata piggybacks on integer bit flags rather than a structured type.

## `sources/binutils-gdb/gas/config/tc-d10v.h`
- Purpose: target glue for the D10V backend.
- Important symbols/config: `TC_D10V`, big-endian output, `TARGET_ARCH bfd_arch_d10v`, `TARGET_FORMAT "elf32-d10v"`, `MD_PCREL_FROM_SECTION`, `LOCAL_LABELS_FB`, `DIFF_EXPR_OK`, `WORKING_DOT_WORD`.
- Integration role: wires `md_cleanup`, `md_do_align`, `tc_frob_label`, `tc_fix_adjustable`, and `md_flush_pending_output` to D10V-specific helpers so pending packed instructions are flushed around labels/alignment/output boundaries.
- Risks/study notes: behavior depends heavily on `d10v_cleanup`; the header makes cleanup part of several generic assembler hooks, so label/alignment timing matters for correctness.

## `sources/binutils-gdb/gas/config/tc-d30v.c`
- Purpose: GAS backend for Mitsubishi D30V, handling 64-bit VLIW bundles, short/long format selection, packing, hazard insertion, and alignment.
- Important symbols/config: `warn_nops`, `Optimizing`, `warn_register_name_conflicts`, `exec_type_enum`, rotating `FixUps`, multiply hazard flags (`cur_mul32_p`, `prev_mul32_p`), explicit-parallel flags, `cur_left_kills_right_p`, and section alignment trackers `d30v_current_align*`.
- Dependencies/integration: uses `opcode/d30v.h` opcode/format/operand tables, GAS frag/fixup machinery, `dwarf2_emit_insn`, ELF section helpers, and D30V relocation codes. Target hooks include `md_assemble`, `md_apply_fix`, `d30v_cleanup`, label/line/alignment helpers, and custom pseudo-ops for `.align`, `.text`, `.data`, `.section`.
- Core behavior: `find_format` chooses among multiple encodings using operand types, range checks, `.s/.l` suffixes, and PC-relative symbol fit tests. `parallel_ok` and `write_2_short` enforce D30V execution-unit and hazard rules. `d30v_align` auto-aligns code/labels and retargets labels moved by alignment. `md_assemble` also inserts NOPs around word-multiply hazards and special “left kills right” cases.
- Risks/study notes: much more stateful than D10V; VLIW hazard rules are encoded procedurally and are hard to validate locally; alignment mutates label frag/value pairs by scanning the symbol list; relocation handling depends on bundle half selection and `_R` variants; symbol/register ambiguity is partly resolved by reparsing.

## `sources/binutils-gdb/gas/config/tc-d30v.h`
- Purpose: target glue for D30V.
- Important symbols/config: big-endian ELF32 D30V, `d30v_symbol_chars` exposing `-` so `->` / `<-` separators parse correctly, `MD_PCREL_FROM_SECTION`, `LOCAL_LABELS_FB`, `WORKING_DOT_WORD`.
- Integration role: installs cleanup/start-line/label/cons-align hooks, plus `TC_START_LABEL` to flush pending VLIW state when labels are seen.
- Risks/study notes: many generic assembler events are redirected into D30V-specific flushing/alignment logic, so front-end sequencing is part of correctness.

## `sources/binutils-gdb/gas/config/tc-dlx.c`
- Purpose: non-CGEN GAS backend for DLX with MIPS-like register aliases, operand-template parsing, and reloc/fixup emission.
- Important symbols/config: opcode hash `op_hash`, global instruction state `the_insn`, HI/LO relocation aliases (`RELOC_DLX_HI16`, `RELOC_DLX_LO16`), special-register definitions via `define_some_regs`, and `.proc`/`.endproc` state in `s_proc`.
- Dependencies/integration: uses `opcode/dlx.h`, ELF DLX headers, `bit_fix.h` support from the header, standard GAS expression/fixup APIs, and custom pseudo-ops inserted via `dlx_pop_insert`.
- Core behavior: `fix_ld_st_operand` rewrites load/store syntax into canonical `rd,rs1,imm`. `parse_operand` handles `%hi/%lo`, numeric registers (`%/$/r/R`), and symbolic expressions. `machine_ip` matches opcode argument templates and populates opcode bits or relocation metadata. `md_assemble` emits the 4-byte instruction and attaches `bit_fixS` metadata for HI/LO/REL field patching.
- Risks/study notes: parser is hand-rolled and string-based; temp buffers are fixed size; semantics borrow MIPS conventions (register names, `.proc`, HI/LO pairing); range checking is limited and often deferred to relocation handling; `the_insn` is reused global state.

## `sources/binutils-gdb/gas/config/tc-dlx.h`
- Purpose: DLX target configuration and fixup wiring.
- Important symbols/config: `TC_DLX`, big-endian ELF32 DLX, `LEX_DOLLAR LEX_NAME`, `TC_FIX_TYPE bit_fixS *`, `ZERO_BASED_SEGMENTS`, `LOCAL_LABELS_FB`, `LOCAL_LABELS_DOLLAR 0`.
- Integration role: redirects pseudo-op insertion, unrecognized `$N:` line handling, and fix adjustability; disables target relax/convert-frag by making them fatal; exposes bit-fix storage via `tc_fix_data`.
- Risks/study notes: the backend depends on `bit_fixS` side data for field-oriented reloc patching; zero-based segments and disabled dollar-local-label mode are target-specific parsing choices worth remembering.

## `sources/binutils-gdb/gas/config/tc-epiphany.c`
- Purpose: CGEN-based assembler backend for Adapteva Epiphany with custom alignment, operand fixups, relaxation, and push/pop macro expansion.
- Important symbols/config: `force_code_align`, `pic_code`, `epiphany_flags`, `GOT_symbol`, `epiphany_insn`, `md_relax_table`, and pseudo-ops overriding `.text`, `.sect`, `.word`, `.cpu`, `.thumb_func`, `.code`.
- Dependencies/integration: built on CGEN (`epiphany_cgen_cpu_open`, `gas_cgen_finish_insn`, `gas_cgen_record_fixup`), ELF Epiphany headers, GAS relax/fixup APIs, and dwarf2 emission. `md_begin` selects little-endian `bfd_mach_epiphany32`.
- Core behavior: `md_assemble` special-cases `push {..}` / `pop {..}` into generated instruction sequences using `r15` as step size. `epiphany_assemble` runs CGEN assembly and then enforces extra LD/ST constraints not captured by CGEN tables. `epiphany_apply_fix` manually patches compact Epiphany relocation formats. Relaxation upgrades short branches/immediates/load-store displacements to longer encodings in `md_estimate_size_before_relax` and `md_convert_frag`.
- Risks/study notes: manual fixup patching is bit-level and architecture-specific; relax conversion reconstructs instructions by mixing old opcode bits with new addends; push/pop are macro expansions rather than real ISA ops; the long option entry `"mepiphany "` includes a trailing space in the visible source, which looks suspicious.

## `sources/binutils-gdb/gas/config/tc-epiphany.h`
- Purpose: target glue for Epiphany’s CGEN backend.
- Important symbols/config: `TC_EPIPHANY`, `TARGET_FORMAT "elf32-epiphany"`, `LITERAL_PREFIXPERCENT_BIN`, `DOUBLESLASH_LINE_COMMENTS`, `TC_HANDLES_FX_DONE`, `TC_CGEN_MAX_RELAX(insn,len) 4`, `O_PIC_reloc O_md1`.
- Integration role: connects final ELF processing, section-flag hook, operand parsing, fix adjustability, relaxation table, alignment filler, and `md_apply_fix` override into generic GAS/CGEN code.
- Risks/study notes: duplicated `TARGET_FORMAT` and `MD_APPLY_SYM_VALUE` macros are harmless here but are maintenance noise; alignment policy is explicit and nontrivial (`MAX_MEM_FOR_RS_ALIGN_CODE` plus `epiphany_handle_align`).

## `sources/binutils-gdb/gas/config/tc-fr30.c`
- Purpose: CGEN-based assembler backend for Fujitsu FR30 with delay-slot warnings, branch relaxation metadata, and special parsing for colon-suffixed instruction spellings.
- Important symbols/config: `last_insn_had_delay_slot`, `md_relax_table`, `fr30_insn`, pseudo-op override for `.word`, and `fr30_is_colon_insn`.
- Dependencies/integration: uses FR30 CGEN descriptors/opcodes, GAS relax and relocation hooks, and `gas_cgen_finish_insn`.
- Core behavior: `md_assemble` assembles through CGEN and warns when a `CGEN_INSN_NOT_IN_DELAY_SLOT` instruction follows a delay-slot producer. `md_cgen_lookup_reloc` maps FR30 operand kinds to BFD relocations. `fr30_is_colon_insn` keeps `ldi:8/20/32` and branch `:d` spellings from being misparsed as labels by temporarily restoring the colon and extending the token.
- Risks/study notes: the colon-instruction logic is a front-end string hack, not parser-driven; `md_convert_frag` is empty in this view, so relax conversion details are elsewhere in GAS/CGEN flow; delay-slot checking is warning-only.

## `sources/binutils-gdb/gas/config/tc-fr30.h`
- Purpose: FR30 target configuration.
- Important symbols/config: `TC_FR30`, big-endian ELF32 FR30, `md_apply_fix gas_cgen_md_apply_fix`, `TC_GENERIC_RELAX_TABLE md_relax_table`, `MD_PCREL_FROM_SECTION`.
- Integration role: installs FR30-specific fix-adjustability and the special `TC_START_LABEL` hook that delegates to `fr30_is_colon_insn` before treating `:` as a label delimiter.
- Risks/study notes: parsing correctness for `ldi:8` / delay-slot forms depends on this header hook, not just the `.c` file.

## `sources/binutils-gdb/gas/config/tc-frv.c`
- Purpose: CGEN-based FR-V assembler with extensive CPU/ABI flag handling, VLIW packing validation, Tomcat-specific nop workarounds, PIC/FDPIC support, and relocation auditing.
- Important symbols/config: `frv_flags`, `frv_mach`, `fr400_audio`, `frv_pic_p`, `frv_pic_flag`, `g_switch_value`, Tomcat debug/stats counters, `FRV_VLIW vliw`, VLIW tracking lists/chains, and pseudo-ops `.eflags`, `.word`, `.picptr`.
- Dependencies/integration: depends on FRV CGEN tables, ELF FRV flags/relocs, `dwarf2_emit_label`, GP-size handling, and many GAS post-pass hooks (`md_cleanup`, `tc_frob_file`, label hooks, custom fixup recording).
- Core behavior: `md_parse_option` drives ELF feature flags and machine selection. `md_assemble` validates target support and VLIW packing via `frv_vliw_add_insn`, adds FR550 accumulator-range checks, and records Tomcat branch/label/nop structure. `frv_tomcat_workaround` later rewrites the VLIW chain to keep only required inserted nop frags. PIC logic includes `frv_pic_ptr`, `frv_force_relocation`, `md_apply_fix` handling for HI/LO/GP/GOT/TLS/function-descriptor relocs, and `frv_frob_file` scanning sections for relocations unsafe under PIC.
- Risks/study notes: this is one of the most stateful backends in the set; Tomcat handling mutates previously emitted frag structure after assembly; PIC correctness depends on a late whole-file relocation audit; multiple ABI/CPU modes share one path, so option interactions matter.

## `sources/binutils-gdb/gas/config/tc-frv.h`
- Purpose: FR-V target glue.
- Important symbols/config: dynamic `TARGET_FORMAT` switching to `elf32-frvfdpic`, big-endian output, `md_cleanup frv_tomcat_workaround`, `TC_FORCE_RELOCATION`, `TC_FORCE_RELOCATION_SUB_LOCAL 1`, `GAS_CGEN_MAX_FIXUPS 1`, custom `HANDLE_ALIGN`.
- Integration role: wires FR-V-specific number formatting, fix adjustability, forced-relocation policy, file-level post-processing, label hook, and custom align fill behavior into generic GAS/CGEN code.
- Risks/study notes: alignment intentionally emits explicit nop words instead of zero fill because zero encodes packed instructions on FR-V; forced-relocation macros are central to avoiding invalid PC-relative simplifications.

## `sources/binutils-gdb/gas/config/tc-ft32.c`
- Purpose: non-CGEN FT32 assembler backend with hand-coded opcode parsing, target relocations, and linker-relaxation support.
- Important symbols/config: `norelax`, `opcode_hash_control`, `pending_reloc`, `ft32_opc_info`, condition-code parser, register parser, and reloc types `BFD_RELOC_FT32_{10,15,17,18,20,RELAX,DIFF32}`.
- Dependencies/integration: uses `opcode/ft32.h`, GAS expressions/fixups, linker-relaxation globals (`linkrelax`), and BFD relocation export via `tc_gen_reloc`.
- Core behavior: `md_begin` hashes opcode metadata and enables `linkrelax` unless disabled by `--no-relax`. `md_assemble` parses opcode width suffixes, register operands (`$rN`, `$sp`, `$cc`, `$fp`), condition mnemonics, immediates, and attaches fixups for field-coded operands. If an instruction can be shortened and no fixed relocation blocks it, it emits a `BFD_RELOC_FT32_RELAX` marker. `md_apply_fix` also rewrites same-section subtraction expressions into `BFD_RELOC_FT32_DIFF32` when relaxation is active.
- Risks/study notes: all encoding is manual bitfield parsing and patching; relocation field writes depend on custom little-endian `md_chars_to_number`; subtraction/relax interaction is subtle and section-sensitive; `pending_reloc` appears only as a sanity check in the visible code.

## `sources/binutils-gdb/gas/config/tc-ft32.h`
- Purpose: FT32 target configuration and linker-relaxation policy.
- Important symbols/config: `TC_FT32`, little-endian output, `TARGET_FORMAT "elf32-ft32"`, fatal placeholder macros for `md_estimate_size_before_relax` / `md_convert_frag`, custom `md_pcrel_from`, `TC_FORCE_RELOCATION`, `TC_VALIDATE_FIX_SUB`, `md_allow_local_subtract`.
- Integration role: tells GAS to preserve relocations in relaxable code/debug sections, validate symbol differences for relax, and avoid resolving same-section subtraction inside code when relaxation could change distances.
- Risks/study notes: the header shows that FT32 relaxation is linker-driven rather than assembler frag-conversion-driven; correctness relies on forcing relocations instead of fully resolving expressions locally.
