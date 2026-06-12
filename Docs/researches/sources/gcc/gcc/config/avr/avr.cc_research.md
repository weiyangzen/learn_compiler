# Research: sources/gcc/gcc/config/avr/avr.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_ca8bdf089523_0001: lines 1-9885
- chunk_d757b4cdfd6d_0002: lines 9886-16968

## Synthesized Findings

### chunk_ca8bdf089523_0001 lines 1-9885

# Chunk Research: chunk_ca8bdf089523_0001

Source path: `sources/gcc/gcc/config/avr/avr.cc`  
Line range: 1-9885

## Scope

This chunk covers the first 9,885 lines of GCC's AVR target backend implementation. It starts at the translation unit header and includes target-wide globals, address-space metadata, option override, expander initialization, function attributes, ABI argument handling, stack frame/prologue/epilogue generation, address legitimacy and operand printing hooks, conditional branch output, flash-memory load support, QI/HI/PSI/SI/SF move output, compare/test output, shift output, plus/add/subtract emitters, and byte-wise bit operations. The chunk ends at the start of `avr_emit_xior_with_shift`, so later bit-combine helpers, cost hooks, builtins, sections, and final `TARGET_*` hook binding are outside this range.

The file is not a normal library API surface. Most visible functions are GCC target hook implementations, machine-description output helpers called from AVR `.md` patterns, and predicate/helper routines used by constraints and instruction attributes.

## APIs And Entry Points

- Global target state and RTX singletons are defined near the top: `avr_arch`, `avr_arch_index`, `avr_addr`, `progmem_section`, `avr_have_dimode`, data-section flags, `n_avr_fuse_add_executed`, `lpm_reg_rtx`, `lpm_addr_reg_rtx`, `tmp_reg_rtx`, `zero_reg_rtx`, CC RTXs, all GPR RTXs, SREG/RAMP* memory RTXs, and constant string RTXs.
- Address-space metadata is exposed through `avr_addrspace[ADDR_SPACE_COUNT]`, covering RAM, `__flash`, numbered flash banks, `__flashx`, and `__memx`, including pointer size, segment number, and default section name.
- Early helper APIs include `avr_chunk`, `avr_byte`, `avr_word`, `avr_int8`, `avr_uint8`, `avr_int16`, `avr_uint16`, `avr_popcount_each_byte`, `avr_xor_noclobber_dconst`, `avr_to_int_mode`, `avr_add_ccclobber`, and `avr_adiw_reg_p`.
- Target/hook-style entry points in this range include `avr_option_override`, `avr_init_expanders`, `avr_regno_reg_class`, `avr_scalar_mode_supported_p`, `avr_set_current_function`, `avr_accumulate_outgoing_args`, `avr_starting_frame_offset`, `avr_initial_elimination_offset`, `avr_build_builtin_va_list`, `avr_return_addr_rtx`, `avr_simple_epilogue`, `avr_incoming_return_addr_rtx`, `avr_expand_prologue`, `avr_declare_function_name`, `avr_epilogue_uses`, `avr_expand_epilogue`, `avr_function_arg_regno_p`, `avr_init_cumulative_args`, and `avr_cond_branch`.
- Addressing and assembly printer hooks in this chunk include `avr_legitimate_address_p`, `avr_legitimize_address`, `avr_print_operand_address`, `avr_print_operand_punct_valid_p`, `avr_print_operand`, `avr_use_by_pieces_infrastructure_p`, `avr_jump_mode`, `avr_final_prescan_insn`, and `avr_asm_final_postscan_insn`.
- ABI argument helpers include `avr_num_arg_regs`, `avr_function_arg`, `avr_function_arg_advance`, and `avr_function_ok_for_sibcall`.
- Flash load and memory move output helpers include `avr_load_libgcc_p`, `avr_xload_libgcc_p`, `avr_fload_libgcc_p`, `avr_load_libgcc_mem_p`, `avr_load_libgcc_insn_p`, `avr_out_lpm`, `avr_out_xload`, `avr_out_fload`, `output_reload_in_const`, `output_movqi`, `output_movhi`, `output_movsisf`, and `avr_out_movpsi`, with many static QI/HI/PSI/SI load/store subroutines.
- Compare, shift, arithmetic, and bit-operation emitters include `avr_canonicalize_comparison`, `avr_maybe_cmp_lsr`, `avr_out_cmp_lsr`, `avr_out_compare`, `avr_out_compare64`, `avr_out_tsthi`, `avr_out_tstpsi`, `avr_out_tstsi`, `avr_out_cmp_ext`, `ashlqi3_out`, `ashlhi3_out`, `avr_out_ashlpsi3`, `ashlsi3_out`, `ashrqi3_out`, `ashrhi3_out`, `avr_out_ashrpsi3`, `ashrsi3_out`, `lshrqi3_out`, `lshrhi3_out`, `avr_out_lshrpsi3`, `lshrsi3_out`, `avr_out_plus_ext`, `avr_out_add_msb`, `avr_out_plus`, `avr_out_plus_set_N`, `avr_out_plus_set_ZN`, `avr_op8_ZN_operator`, `avr_out_op8_set_ZN`, `avr_len_op8_set_ZN`, and `avr_out_bitop`.

## Control Flow

Initialization starts with `avr_option_override`, which disables or warns about unsupported options, resolves `-mmcu=` through `avr_set_core_architecture`, computes common SFR RAM addresses, initializes per-function machine status allocation, and registers an extra AVR peephole2 pass after `avr-fuse-move`. `avr_init_expanders` then creates hard-register RTX singletons, SREG/RAMP memory RTXs, CC mode RTXs, and disables DImode support for Tiny cores.

Function processing flows through `avr_set_current_function`, which caches AVR-specific attributes into `cfun->machine`, validates mutually exclusive ISR/OS attributes, validates ISR signatures, and emits AVR-LibC naming diagnostics. Stack layout helpers compute outgoing argument contribution, frame offsets, saved hard-register sets, and whether frame pointers are mandatory.

Prologue expansion branches heavily on naked, interrupt/signal, `OS_task`, `OS_main`, `-mcall-prologues`, frame size, 8-bit stack pointer availability, and GAS ISR prologue support. Classic ISR prologues push zero/tmp/SREG and clear `__zero_reg__`; GAS ISR prologues emit `gasisr` markers and let the assembler decide some saves. Frame setup either calls shared prologue save code or emits explicit pushes and stack/frame-pointer adjustment, choosing between candidate stack-adjust sequences by computed instruction length. Epilogue expansion mirrors the frame teardown, restores saved registers and RAMP registers in reverse, emits GAS ISR epilogue markers when needed, and finishes with `return` unless it is a sibling call.

Address legitimacy accepts constant addresses, X/Y/Z base registers, pre-decrement/post-increment pointer forms, and nonnegative base-plus-displacement forms that fit AVR `ldd/std` offsets. It has Tiny-specific restrictions for `absdata`/program-memory-visible symbols and special frame-pointer handling for large offsets. `avr_legitimize_address` forces some Tiny constants and oversized offsets into registers before reload.

Instruction output helpers mostly follow one convention: if `plen == nullptr`, call `output_asm_insn` through `avr_asm_len`; if `plen != nullptr`, compute the sequence length without output. Some older helpers return raw template strings and set `*l` directly. Many emitters have optimized constant-count or constant-value paths first, then fall back to generic byte loops.

Move control flow starts with address-space checks. Flash loads dispatch to `avr_out_lpm`, `avr_out_xload`, or `avr_out_fload` depending on address space and hardware support. RAM moves split by destination kind, source kind, mode width, constant address versus pointer address, X/Y/Z base register, displacement size, `AVR_TINY`, `AVR_XMEGA`, volatile memory, and whether base registers are dead after the instruction.

Comparison output canonicalizes difficult conditions where possible, then emits byte-wise compare sequences. It uses `SBIW/ADIW`, `CPI`, `CP/CPC`, `SBCI`, scratch `LDI`, byte OR/AND reductions, and special high-byte tests depending on condition, constant shape, destination register class, and whether the compared register can be clobbered.

Shift output is split by mode and direction. Constant shifts have many hand-tuned cases using repeated shifts, `swap`, masks, `bst/bld`, `movw`, `mul/muls`, and clear/sign-fill patterns. Variable or unhandled constant shifts go through `avr_out_shift_with_cnt`, which chooses an inline sequence or loop with a scratch register, tail-byte stop mask, `__zero_reg__`, or saved LD-register scratch.

Addition/subtraction output is byte-wise. `avr_out_plus` normalizes saturating versus modular operations, tests both add-style and subtract-style sequences for constants, and delegates to `avr_out_plus_1`. Saturating paths branch on carry or overflow and materialize signed/unsigned saturation values, using libgcc calls for some 64-bit cases. `avr_out_plus_ext` handles zero/sign-extended small operands; `avr_out_add_msb` adds or subtracts a sign-bit condition.

## State And Invariants

- `avr_arch` and `avr_arch_index` must be valid after option override; many later decisions depend on architecture feature macros such as `AVR_TINY`, `AVR_XMEGA`, `AVR_HAVE_MOVW`, `AVR_HAVE_ADIW`, `AVR_HAVE_LPMX`, `AVR_HAVE_ELPMX`, `AVR_HAVE_RAMP*`, and PC/SP width predicates.
- `avr_addr` holds architecture-relative SFR RAM addresses for SREG, CCP, RAMPD/X/Y/Z, and SP bytes. `avr_init_expanders` turns these into volatile MEM RTXs.
- `cfun->machine` stores AVR per-function state: attributes, GAS ISR state, stack usage, tail-call failure tracking, whether diagnostics were checked, and whether `.L__stack_usage` is required.
- `__zero_reg__` is a core invariant. Many sequences assume it contains zero and explicitly restore it after `mul`, temporary zero-register use, or ISR prologue setup.
- `tmp_reg_rtx`, `lpm_reg_rtx`, Z, X, Y, SREG, and RAMP* have implicit architectural roles. Several helpers guard overlap cases with `reg_overlap_mentioned_p`, `reg_unused_after`, temporary saves, or `fatal_insn`.
- Instruction length accounting must match actual templates. Some callers use lengths for alternatives, branch ranges, attributes, or candidate selection; mismatch risks bad scheduling, wrong branch choice, or assembler length errors.
- Volatile 16-bit memory accesses intentionally force low-byte-first or high-byte-first ordering depending on core family to preserve I/O register semantics.
- Tiny cores lack some registers and addressing forms, so Tiny-specific emitters emulate `ADIW/SBIW` and `LDD/STD` behavior using `subi/sbci`, temporary registers, and explicit pointer restoration.

## Dependencies

- GCC core RTL/tree infrastructure: `rtx`, `rtx_insn`, `machine_mode`, `tree`, hard register sets, `cfun`, `crtl`, dataflow liveness, reload/LRA state, `output_asm_insn`, `emit_insn`, `gen_*` patterns, target hooks, diagnostics, and section/symbol flag machinery.
- AVR target headers and generated files define register numbers/classes, architecture tables, MCU tables, feature macros, address-space enum values, machine function layout, constraints, predicates, and generated instruction constructors such as `gen_movhi_sp_r`, `gen_gasisr`, `gen_call_prologue_saves`, and `gen_epilogue_restores`.
- AVR machine-description patterns call the output helpers in this chunk for moves, loads, shifts, compares, arithmetic, branch output, and instruction lengths.
- Libgcc support is assumed for some flash and 64-bit operations, including `__load_*`, `__xload_*`, `__fload_*`, `__clr_8`, and `__sbc_8` style helper calls.
- Assembler/linker capabilities are captured by configure-time macros such as `HAVE_AS_AVR_MGCCISR_OPTION`, `HAVE_LD_AVR_AVRXMEGA*_FLMAP`, and `HAVE_LD_AVR_AVRXMEGA3_RODATA_IN_FLASH`.
- AVR-LibC naming conventions are conditionally referenced for ISR vector warnings and compatibility diagnostics when `WITH_AVRLIBC` is defined.

## Risks

- The source contains many architecture-specific overlap exceptions. Small changes to byte order, temporary register choice, or `reg_unused_after` handling can corrupt pointer registers, especially for X/Y/Z self-overlap and Tiny emulation paths.
- Prologue/epilogue correctness depends on exact symmetry between save and restore conditions for RAMPD/X/Y/Z, GAS ISR state, frame-pointer saves, and call-prologue minimization. Divergence can silently break interrupts or unwinding.
- The instruction length side channel is fragile. Emitters mix `avr_asm_len`, negative length replacement, direct `*l = ...` returns, and raw template output. Any template edit must update length accounting.
- `__zero_reg__` is intentionally used as both a constant zero and occasional scratch. Missing a `clr __zero_reg__` after `mul` or Tiny temporary use would break later generated code.
- Address-space handling spans tree declarations, MEM RTX address spaces, symbol flags, linker section policy, and flash load emitters. A local fix in this chunk may be incomplete without checking later section and address-space hooks.
- `avr_print_operand` uses a static two-call state for `%T/%t` operands. Incorrect template pairing could leave stale register state and produce misleading assembler.
- `avr_out_plus_1` and saturation logic rely on condition-code side effects of AVR instructions. Reordering byte operations or replacing instructions can change SREG.N/Z/V/C semantics even if the numeric result is unchanged.
- Some diagnostics use `avr_insn_location`, which is updated by final prescan and reset by final postscan. Assembly-output warnings may point to the wrong place if that lifecycle is disrupted.

## Unresolved Cross-Chunk References

- The chunk ends just after the comment and start of `avr_emit_xior_with_shift`; the function body and subsequent bit-combine helpers continue after line 9885.
- Cost model hooks, register allocation hooks, section selection, address-space hook implementations, builtins, final file output, and the `TARGET_*` macro bindings occur later in `avr.cc` and are not visible here.
- Prototypes and generated declarations used here are defined in AVR headers, generated `.md` output, and other GCC internals outside this chunk.
- Many predicates referenced by output helpers, such as `avr_sp_immediate_operand`, `io_address_operand`, `text_segment_operand`, `const_0mod256_operand`, `op8_ZN_operator`, and related constraint predicates, are defined outside this visible range or generated from machine descriptions.
- The exact structure of `machine_function`, `avr_arch_t`, `avr_mcu_t`, `CUMULATIVE_ARGS`, and address-space enums must be confirmed in headers outside this chunk.
- The report does not cover later functions that consume `progmem_section`, data-section tracking flags, builtin descriptions, or final assembler file start/end behavior.


### chunk_d757b4cdfd6d_0002 lines 9886-16968

# Chunk Research: chunk_d757b4cdfd6d_0002

Source: `sources/gcc/gcc/config/avr/avr.cc`, lines 9886-16968.

## Scope Overview

This chunk covers the back half of the AVR GCC target implementation. It includes assembler output helpers for bit operations, sign extension, stack-pointer adjustment, fixed-point conversion and rounding, byte-rotate expansion, reload constants, jump table emission, `cpymem`, delay/nop builtins, insert-bits builtins, front-end attribute handling, program-memory/address-space hooks, section selection, register allocation policy, cost modeling, calling-convention return values, hard-register legality, inline asm adjustment, floating mode selection, and the final `targetm` hook initializer.

The code is mostly target hook glue and output/expander workers. Most routines either emit RTL using `emit_insn`/`emit_move_insn`, emit assembly through `avr_asm_len`/`output_asm_insn`, or configure GCC target hooks/macros.

## APIs and Entry Points

- Lines 9891-10378 define output helpers for bitwise and bit extraction/insertion patterns: `avr_emit_xior_with_shift`, `avr_out_sign_extend`, `avr_out_addto_sp`, `avr_out_insert_notbit`, `avr_out_insv`, `avr_out_extr`, and `avr_out_extr_not`.
- Lines 10400-10982 implement fixed-point output helpers: `avr_out_fract` for conversions and `avr_out_round` for saturating add plus mask-style rounding.
- Lines 10992-11242 provide rotate-byte splitting and `ADJUST_INSN_LENGTH` dispatch through `avr_rotate_bytes` and `avr_adjust_insn_length`.
- Lines 11256-12462 cover assembly/object emission and attributes: `avr_assemble_integer`, class spill/nregs hooks, attribute handlers, address attribute evaluation, address-space support, program-memory classification, attribute insertion, section callbacks, section flags, symbol encoding, section selection, and file start/end hooks.
- Lines 12481-14390 cover register allocation order, move/memory costs, RTL/insn/address costs, extra memory constraint `Q`, return-value registers, hard-register mode rules, base-register legality, and constant reload helpers.
- Lines 14409-14853 cover jump table emission, conditional register usage, scratch/rename restrictions, bit-test branch assembly, sign extract, skip-and-operate expanders, constructor/destructor hooks, return-in-memory, and switch threshold.
- Lines 14868-15159 define address-space pointer modes, legitimate address and conversion hooks, subset/conversion warning policy, and address-space containment tests.
- Lines 15173-15543 include combined-insn validation, hard-register operand repair helpers, nonzero-bit helper, `cpymemhi` expansion, and `cpymem` assembly output.
- Lines 15552-15956 implement delay/nop expansion and the `insert_bits` mapping model, decomposition optimizer, bit mover, and assembler output worker.
- Lines 15964-16690 define AVR builtin IDs/descriptors, builtin initialization, default expansion, special expansion checks, and builtin folding.
- Lines 16696-16744 define inline asm CC clobber insertion, C floating type mode selection, float compare library ABI detail, and unwind word mode.
- Lines 16753-16968 bind many functions from this chunk and earlier chunks into `targetm`.

## Control Flow

Instruction length adjustment is centralized in `avr_adjust_insn_length` at line 11139. It ignores debug/unrecognized instructions, reads the `adjust_len` attribute, extracts operands, and dispatches to many output helpers. This chunk owns several dispatch targets (`ADDTO_SP`, `INSV`, `EXTR`, `EXTR_NOT`, `SFRACT`, `UFRACT`, `ROUND`, `SEXT`, `SEXTR`, `CPYMEM`, `INSERT_BITS`, `INSV_NOTBIT`) while many others are defined outside the chunk.

The fixed-point conversion worker `avr_out_fract` is a multi-stage state machine. It computes operand metadata, decimal-point byte offsets, sign/zero-extension counts, optional rounding setup, payload copy/clear order, carry preservation before clobbers, left/right one-bit shifts for signed/unsigned fractional layout mismatches, and final sign or zero extension. It relies on internal flags such as `sign_in_carry`, `msb_in_carry`, `lsb_in_tmp_reg`, `lsb_in_carry`, and `frac_rounded` to avoid losing bits during overlapping register moves.

Attribute handling starts from table entries at lines 11533-11560 and flows into `avr_insert_attributes`, `avr_encode_section_info`, `avr_section_type_flags`, and `avr_asm_select_section`. Attribute validation is split: early structural checks happen in handlers, const/progmem checks are inserted later, and final RTL symbol flags are set in `avr_encode_section_info`.

Address-space flow is split between front-end diagnostics and RTL address handling. `avr_addr_space_supported_p` rejects unsupported spaces; `avr_nonconst_pointer_addrspace` and `avr_pgm_check_var_decl` reject writable pointers into non-generic spaces; `avr_addr_space_legitimate_address_p` enforces Z-register forms for flash spaces; `avr_addr_space_convert` expands 16-bit/24-bit pointer conversions; `avr_convert_to_type` emits warning-backed `ADDR_SPACE_CONVERT_EXPR` nodes for risky conversions.

Builtin flow starts with `avr_init_builtins`, which constructs function types and registers definitions from `builtins.def`. `avr_expand_builtin` performs argument validation for special builtins, expands delay/nop loops, warns about no-effect fixed-point rounding, falls back to libgcc calls if no insn code exists, or uses `avr_default_expand_builtin`. `avr_fold_builtin` folds constant or algebraically reducible builtins before expansion.

The final target initialization block uses preprocessor `#undef/#define` to connect GCC hooks to functions. This is the integration point that makes many earlier helper functions observable by GCC.

## State and Data

Important mutable global state touched here includes `avr_need_clear_bss_p`, `avr_need_copy_data_p`, and `avr_has_rodata_p`, which are set by common/BSS/data section callbacks and read at file end to emit `__do_clear_bss`/`__do_copy_data` references.

Symbol flags are central state for address and memory-space decisions. `avr_encode_section_info` sets `AVR_SYMBOL_SET_ADDR_SPACE`, `SYMBOL_FLAG_IO_LOW`, `SYMBOL_FLAG_IO`, `SYMBOL_FLAG_ADDRESS`, `AVR_SYMBOL_FLAG_TINY_PM`, and `AVR_SYMBOL_FLAG_TINY_ABSDATA`. Later address evaluation and printing paths depend on these flags.

Register allocation state is mutated through `reg_alloc_order`, `fixed_regs`, `call_used_regs`, and `reg_class_contents`, especially for AVR Tiny. Hard-register policy also consults `reload_completed`, `frame_pointer_needed`, `df_regs_ever_live_p`, and `cfun->machine` interrupt/signal flags.

Builtin state is stored in the GTY-managed `avr_bdesc[AVR_BUILTIN_COUNT]`, initialized from `builtins.def` in parallel with `enum avr_builtin_id`. Each descriptor stores an insn code, arity, and builtin function decl.

The insert-bits optimizer uses encoded 8-nibble maps. `avr_map_op` lists candidate pre-transform operations and their inverse maps/costs. `avr_map_metric`, `avr_map_decompose`, `avr_move_bits`, and `avr_out_insert_bits` share this representation.

## Dependencies

This chunk depends heavily on GCC RTL/tree infrastructure: `rtx`, `rtx_insn`, `tree`, `machine_mode`, `addr_space_t`, `section`, `emit_insn`, `expand_expr`, `fold_build*`, `build_function_type_list`, `default_elf_*`, `targetm`, `recog_data`, `insn_data`, `GET_CODE`, `XEXP`, `SET_SRC`, `SET_DEST`, and mode/address-space helper macros.

AVR-specific dependencies visible but defined outside this chunk include `avr_asm_len`, `avr_byte`, `avr_word`, `avr_out_bitop`, `avr_out_plus`, `avr_out_plus_ext`, `avr_out_set_some`, shift/comparison/move output helpers, `output_reload_in_const`, `avr_legitimate_address_p`, `avr_legitimize_address`, `avr_print_operand*`, `avr_option_override`, `avr_set_current_function`, frame/call-argument hooks, and many `gen_*` RTL pattern constructors.

Machine description and generated-code dependencies include `builtins.def`, `CODE_FOR_*`, `gen_delay_cycles_*`, `gen_cpymem_*`, `gen_sbrx_branchqi_split`, `get_attr_adjust_len`, `get_attr_length`, `get_attr_type`, `ADJUST_LEN_*`, and final `gt-avr.h`.

Target-option and architecture dependencies include `AVR_TINY`, `AVR_HAVE_MOVW`, `AVR_HAVE_MUL`, `AVR_HAVE_JMP_CALL`, `AVR_HAVE_LPMX`, `AVR_HAVE_ELPMX`, `AVR_HAVE_RAMPZ`, `AVR_XMEGA`, `TARGET_FRACT_CONV_TRUNC`, `TARGET_ORDER_*`, `TARGET_CVT`, `TARGET_ABSDATA`, `avropt_*`, `avr_arch`, `avr_addr`, `avr_addrspace`, and logging flags under `avr_log`.

## Risks and Edge Cases

- Fixed-point conversion is high-risk because it mixes overlapping register copies, carry/T flag preservation, optional rounding, sign extension, and architecture-specific `movw` shortening. Off-by-one errors in `offset`, `sign_bytes`, `zero_bytes`, or temporary-clobber checks can silently miscompile conversions.
- Several assembly-output helpers rely on `reg_unused_after` and `reg_overlap_mentioned_p` to decide whether source registers may be clobbered. Incorrect liveness assumptions can corrupt live values, especially in bit insertion/extraction and sign extension.
- `avr_adjust_insn_length` must stay synchronized with machine-description `adjust_len` attributes. Missing or stale cases cause wrong instruction lengths, branch ranges, or assembler output length accounting.
- Address attributes (`io`, `io_low`, `address`) intentionally mark variables volatile and redirect output through a TLS common-section workaround. This is fragile because it depends on symbol flags, `DECL_COMMON`, TLS model mutation, and the noswitch section callback behavior.
- Program-memory placement has C++-specific array peeling and delayed diagnostics. Dynamic initialization, uninitialized progmem, aliases, and address-space qualified types can interact in non-obvious ways.
- Cost functions are heuristic and pattern-specific. Comments mention active PR workarounds such as PR118012, PR81444, PR78883, PR90622, PR112952, PR116953, and PR121277; changes here can alter combine/register-allocation decisions beyond the local patterns.
- Jump table emission bypasses standard rodata handling and manually manages sections/subsections. This must remain consistent with linker relaxation, `--gc-sections`, user section attributes, and AVR-SD valid-opcode requirements.
- `avr_emit_cpymemhi` hand-allocates Z and X registers and uses monolithic loop insns to avoid allocator spills. Any change to register assumptions, `TMP_REGNO == LPM_REGNO`, or address-space modes can break the loop.
- `avr_out_insert_bits` computes lengths by calling itself-related helpers with fake operands. This is useful but easy to desynchronize if constraints, reload behavior, or output sequences change.
- `avr_emit3_fix_outputs` uses a static recursion lock around generated expanders. This prevents self-recursion but makes nested expansion behavior sensitive to reentrancy assumptions.

## Unresolved Cross-Chunk References

- The beginning of `avr.cc` likely defines global AVR structures, logging, architecture tables, register RTX objects, address-space metadata, and most macros used throughout this chunk.
- Many output helpers dispatched by `avr_adjust_insn_length` are outside this chunk: move, reload, arithmetic, shift, compare, xload/fload, bitop, plus, and test helpers need earlier/later chunk review for full behavior.
- Prologue/epilogue, argument passing, frame-pointer, sibling-call, option override, mode support, varargs, print operand/address, mode-dependent address, by-pieces infrastructure, inlining, comparison canonicalization, and final postscan hooks are referenced in the `targetm` initializer but defined outside this line range.
- Machine-description files define the patterns, attributes, constraints, and `gen_*` functions assumed by this code. Full correctness requires correlating these helpers with `avr.md`, constraints, predicates, and generated `insn_data`.
- `builtins.def` supplies builtin names, arities, types, insn codes, libgcc fallbacks, and attributes; only the consumer logic is visible here.
- Section and symbol behavior depends on GCC varasm/symtab defaults and AVR linker scripts, especially for `.progmem*.data`, `.jumptables.gcc.*`, `.init9`, `.noinit`, and Tiny flash/RAM address offsets.

