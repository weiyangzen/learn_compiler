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
