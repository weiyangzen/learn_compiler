# Research: sources/gcc/gcc/config/frv/frv.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_2e24ccb4116f_0001: lines 1-8898
- chunk_cb1d23c9abeb_0002: lines 8899-9449

## Synthesized Findings

### chunk_2e24ccb4116f_0001 lines 1-8898

# Chunk Research: chunk_2e24ccb4116f_0001

Source path: `sources/gcc/gcc/config/frv/frv.cc`
Line range: 1-8898

## Scope

This chunk contains almost all of the FR-V GCC target implementation in `frv.cc`: target hook registration, option and register setup, stack-frame layout, prologue/epilogue expansion, varargs, block move/clear expansion, assembler operand printing, argument and return ABI hooks, address legitimacy and TLS/FDPIC lowering, move emission, conditional branch/move splitting, if-conversion support, trampoline/reload/register-class hooks, VLIW packet reorganization, membar optimization, builtin registration, libfunc naming, and most builtin expansion helpers. The chunk ends at the declaration/signature start for `frv_expand_load_builtin`, so the load builtin body and the final builtin dispatcher are cross-chunk continuations.

## APIs And Hooks

The file initializes `struct gcc_target targetm = TARGET_INITIALIZER` after mapping many target hooks to FR-V functions. Important hook implementations in this range include:

- Assembly hooks: `frv_print_operand`, `frv_print_operand_address`, `frv_print_operand_punct_valid_p`, `frv_function_prologue`, `frv_function_epilogue`, `frv_assemble_integer`, constructor/destructor hooks declared for later, and `frv_asm_output_mi_thunk`.
- Option and register hooks: `frv_option_override`, `frv_conditional_register_usage`, `frv_secondary_reload`, `frv_class_likely_spilled_p`, `frv_hard_regno_nregs`, `frv_hard_regno_mode_ok`, and `frv_modes_tieable_p`.
- Calling convention hooks: `frv_must_pass_in_stack`, `frv_arg_partial_bytes`, `frv_function_arg`, `frv_function_incoming_arg`, `frv_function_arg_advance`, `frv_function_arg_boundary`, `frv_function_value`, `frv_libcall_value`, plus exported helpers such as `frv_init_cumulative_args`, `frv_function_value_regno_p`, `frv_initial_elimination_offset`, `frv_expand_builtin_saveregs`, and `frv_expand_builtin_va_start`.
- Address and constant hooks: `frv_legitimate_address_p`, `frv_legitimize_address`, `frv_legitimate_constant_p`, `frv_cannot_force_const_mem`, `frv_find_base_term`, `frv_legitimate_memory_operand`, and TLS/FDPIC helpers.
- Optimization/reorg hooks: `frv_reorg`, `frv_issue_rate`, packet packing helpers, and membar optimization.
- Builtin hooks: `frv_init_builtins`, `frv_expand_builtin` is only forward-declared here and implemented after this chunk; this chunk defines the builtin tables and most category-specific expansion helpers.

Several functions are non-static because they are referenced by generated machine description code or target macros outside this file, including `frv_stack_info`, `frv_debug_stack`, `frv_expand_prologue`, `frv_expand_epilogue`, `frv_expand_block_move`, `frv_expand_block_clear`, `frv_asm_output_opcode`, `frv_final_prescan_insn`, `frv_dynamic_chain_address`, `frv_return_addr_rtx`, `frv_index_memory`, `frv_emit_move`, `frv_emit_movsi`, move-output helpers, split helpers, if-conversion hooks, `frv_trampoline_size`, `frv_secondary_reload_class`, `frv_adjust_field_align`, `frv_class_max_nregs`, `frv_select_cc_mode`, `frv_acc_group`, and `frv_matching_accg_for_acc`.

## Control Flow

Target initialization starts in `frv_option_override`: it merges CPU defaults with explicit target flags, handles `-mlibrary-pic`, sets small-data defaults, disables unaligned SI assembly output for PIC/FDPIC, enables linked frame pointer and membar optimization defaults, resolves DFA unit codes, initializes the type-to-unit cache, and sets `init_machine_status`.

Stack frame control flow is centered on `frv_stack_info`. It builds register save ranges, determines varargs/stdarg state, scans live callee-saved registers and special registers, chooses single-word versus double-word saves, aligns frame sections, assigns offsets, and caches the result after reload. `frv_expand_prologue` consumes that layout to adjust SP, optionally set FP, store FP/LR/struct/stdarg registers, save standard callee-saved ranges, block scheduling around stdarg saves, and initialize PIC state. `frv_expand_epilogue` reverses the layout: restores SP from FP for dynamic stack cases, restores callee-saved registers, loads LR or chooses LR directly, restores FP, deallocates the frame, handles `eh_return`, and emits or preserves the return address. `frv_function_prologue` also performs final VLIW packing and has a far-jump special case that saves LR in `gr3` and rewrites return patterns when no stack frame exists.

Address and move lowering flow through `frv_emit_move` and `frv_emit_movsi`. TLS `SYMBOL_REF`s are lowered through `frv_legitimize_tls_address`. FDPIC symbols are classified as function descriptors, GOT/GOTOFF/GPREL references, local read-only constants, small-data references, or constant-pool references before emitting the appropriate generated RTL pattern. Non-FDPIC PIC and small-data modes select PIC or SDA base registers. Address legitimacy is stricter for conditional execution and multiword modes: constant offsets must fit 12 bits, TLS symbols are rejected as direct addresses, and register-plus-register addressing is restricted for multiword memory.

Conditional operations use `frv_emit_comparison` to choose CC mode and allocate or use fixed CC registers, then build branch, SCC, conditional move, min/max, abs, and split sequences. The if-conversion hooks (`frv_ifcvt_modify_tests`, `frv_ifcvt_modify_multiple_tests`, `frv_ifcvt_modify_insn`, `frv_ifcvt_modify_final`, `frv_ifcvt_modify_cancel`) inspect liveness, allocate scratch GPR/CR/CC registers, insert deferred check/logical instructions, rewrite constants and memory references into conditional-execution-compatible forms, and either commit or discard the deferred edits.

Machine-dependent reorganization has two related paths. `frv_reorg` runs before final output: it optionally removes redundant membars, registers available nop patterns, estimates branch lengths, walks packets, fills unused integer/media units with nops, and pads fall-through labels. `frv_pack_insns`, called from the assembly prologue path, performs last-minute packet ordering and marks packet members with `PACKING_FLAG_P`, which `frv_asm_output_opcode` later turns into `.p` opcode suffixes during final output.

Builtin initialization creates GCC builtin declarations for FR-V media, accumulator, prefetch, IACC, and volatile read/write APIs. Expansion helpers read tree call arguments, validate immediate/accumulator arguments, coerce operands to required predicates, generate target RTL with `GEN_FCN`, and emit the resulting insns. The chunk reaches `frv_expand_load_builtin` at the boundary; its full control flow is outside this chunk.

## State

Global and static state in this chunk includes:

- `frv_unit_codes` and `frv_type_to_unit`, initialized by option override and used to map instruction attributes to DFA units.
- `frv_nops` and `frv_num_nops`, populated during reorg with `nop`, `mnop`, and `fnop` patterns according to enabled media/floating support.
- `frv_stack_cache`, populated after reload by `frv_stack_info` and cleared in `frv_function_epilogue`.
- `frv_ifcvt`, a static conversion context containing deferred insn lists, temp register allocation state, nested CC rewrite sets, scratch registers, scratch insn bitmap, CR/CC temporaries, and nested-if tracking.
- `regno_reg_class`, filled during option override with the minimal class for each hard register.
- `frv_insn_packing_flag` and `frv_insn_operands`, used by final assembly output to decide `.p` suffix insertion and operand substitution.
- `frv_packet`, the packetizer’s mutable DFA/register/memory/group state, plus `frv_packet_address` for alignment padding.
- Per-function `machine_function` state: `frame_needed` and `has_membar_p`.
- GCC global backend state is read or written in many places: `target_flags`, `flag_pic`, `g_switch_value`, `fixed_regs`, `call_used_regs`, `global_regs`, `crtl`, `cfun`, `frame_pointer_needed`, reload flags, `df_regs_ever_live_p`, and `current_function_static_stack_size`.

The code relies on mode bits in RTL instructions for packing state: `TImode` marks an instruction to be packed with the next instruction, and `VOIDmode` clears it.

## Dependencies

This chunk depends heavily on GCC backend infrastructure from the included headers: RTL constructors and predicates, tree/type APIs, dataflow liveness, reload/LRA hooks, target hooks, scheduler DFA APIs, optabs/libfunc setup, CFG iteration, if-conversion, diagnostics, and assembler output helpers.

Machine-specific dependencies come from FR-V headers and generated files outside this chunk: register numbering and predicates such as `GPR_P`, `FPR_P`, `ACC_P`, `CR_P`, `CC_P`; CPU/target flags such as `TARGET_FDPIC`, `TARGET_PACK`, `TARGET_MEDIA`, `TARGET_HARD_FLOAT`, `TARGET_DWORD`, and `TARGET_OPTIMIZE_MEMBAR`; relocation constants like `R_FRV_GOT12`, `R_FRV_GPREL12`, and TLS relocation IDs; generated insn codes, attributes, predicates, and generators such as `CODE_FOR_optional_membar_*`, `gen_symGOTOFF2reg`, `gen_tls_*`, `gen_stack_adjust`, and `get_attr_type`.

Runtime/ABI dependencies include FR-V calling convention constants (`FIRST_ARG_REGNUM`, `LAST_ARG_REGNUM`, `RETURN_VALUE_REGNUM`, `LR_REGNO`, `FRAME_POINTER_REGNUM`), ABI libfunc names (`__addll`, `__divf`, etc.), trampoline helper `__trampoline_setup`, and assembler support for PIC/FDPIC directives and relocations such as `.picptr`, `#gottlsdesc*`, `#gotoff*`, and `#gprel*`.

## Risks

Stack layout correctness is high risk. `frv_stack_info` combines varargs, struct return, callee saves, LR/FP slots, PIC use, EH return registers, dword pairing, and alignment. Any mismatch between saved offsets, elimination offsets, prologue stores, epilogue loads, or DWARF frame notes can break unwinding or calls.

FDPIC/TLS lowering is fragile because symbolic constants cannot be freely introduced after reload. `frv_emit_movsi` explicitly asserts that FDPIC unspec generation happens before reload, and `frv_legitimate_constant_p` rejects symbolic FDPIC constants that would require the pseudo FDPIC register later. Changes here can create reload-time ICEs or invalid PIC relocations.

Assembler printing assumes address validation already filtered unsafe shapes. For example, `frv_print_operand_memory_reference` can fatal on unexpected `PLUS`, `CONST`, or register forms. If `frv_legitimate_address_p_1` and predicates diverge from print support, valid RTL may become unprintable.

Conditional execution uses global scratch state and liveness-derived allocation. Bugs in `frv_ifcvt` can silently clobber registers, especially around nested conditional execution, scratch constants moved out of conditional form, and rewritten CC/CR pairs.

VLIW packetization mutates final RTL order and encodes packet boundaries in instruction modes. It depends on scheduler DFA behavior, issue-rate flags, branch/EH packet endings, memory/register dependency checks, and nop insertion. Incorrect conflict detection or packet sorting can produce invalid instruction packets even if the original RTL was semantically correct.

Membar optimization removes volatile ordering barriers based on local and successor-block summaries. It treats unknown calls and volatile references conservatively, but address cookies and doubleword equivalence are approximate; missed invalidation of an address or register use could remove a required barrier.

Builtin tables and expansion helpers are hand-aligned with generated instruction operand numbering. Several helpers pass hard-coded operand indices to predicates and `GEN_FCN`; table/MD drift can cause wrong diagnostics, invalid RTL, or ICEs.

## Unresolved Cross-Chunk References

- `frv_expand_load_builtin` begins at lines 8897-8898 but its body continues after this chunk. Its exact handling of `__builtin_read*` return values, membar emission, and `has_membar_p` state belongs to the next chunk.
- Store builtin expansion, special-case builtin expanders, `frv_expand_builtin`, small-data classification `frv_in_small_data_p`, final cost hooks, constructor/destructor output, struct value hook, DWARF TLS output, and `gt-frv.h` inclusion are declared or implied here but implemented after line 8898.
- Many generated instruction patterns, constraints, predicates, register constants, relocation enum values, builtin enum values, and stack structs are referenced from FR-V machine description/header files outside this source chunk.
- The actual machine description templates that call exported helpers such as `output_move_single`, `output_move_double`, `frv_split_*`, and builtin expanders are outside this chunk, so operand ordering assumptions are visible but not independently verifiable here.


### chunk_cb1d23c9abeb_0002 lines 8899-9449

# Chunk Research: chunk_cb1d23c9abeb_0002

Source path: `sources/gcc/gcc/config/frv/frv.cc`
Line range: 8899-9449

## Scope

This chunk covers the tail of the FR-V target backend implementation. It begins inside `frv_expand_load_builtin`, then defines the matching store builtin expander, several special FR-V media/IACC accumulator builtin expanders, the central `frv_expand_builtin` target hook, and late target hooks for small-data placement, RTL cost modeling, constructor/destructor emission, aggregate return value registers, and DWARF TLS DTP-relative assembly output. The chunk ends at the generated GTY include `#include "gt-frv.h"`.

The visible code is mostly target-hook glue: it maps GCC tree-level builtin calls and target hooks onto FR-V machine description instruction patterns, target option predicates, section selection, and assembly-emission helpers.

## APIs And Entry Points

- `frv_expand_load_builtin(enum insn_code icode, machine_mode target_mode, tree call, rtx target)` is entered from the `bdesc_loads` scan in `frv_expand_builtin`. It reads an address argument, builds a volatile memory reference in the mode required by the selected insn pattern, loads into a register target, emits the associated memory barrier/read side-effect pattern, marks the current function as requiring a membar, and returns the loaded result.
- `frv_expand_store_builtin(enum insn_code icode, tree call)` handles `__builtin_write*` forms. It reads an address and value, converts the address to a volatile memory reference, moves the forced-register value into memory, emits the associated write barrier pattern, marks `cfun->machine->has_membar_p`, and returns `NULL_RTX`.
- `frv_expand_mdpackh_builtin(tree call, rtx target)` expands the special `MDPACKH` builtin. It packs four `HImode` arguments into the low halves of selected words within two `DImode` temporaries, emits clobbers for the uninitialized high halves, then emits `CODE_FOR_mdpackh`.
- `frv_expand_mclracc_builtin(tree call)` expands `MCLRACC` by translating its integer accumulator argument through `frv_int_to_acc` and emitting `CODE_FOR_mclracc`.
- `frv_expand_noargs_builtin(enum insn_code icode)` emits no-argument media/accumulator operations whose machine pattern still accepts `const0_rtx`, such as `mtrap` and `mclracca4/8`.
- `frv_expand_mrdacc_builtin(enum insn_code icode, tree call)` expands accumulator or accumulator-guard reads into a fresh `SImode` pseudo register.
- `frv_expand_mwtacc_builtin(enum insn_code icode, tree call)` expands accumulator or accumulator-guard writes after validating the accumulator argument and legitimizing the value operand.
- `frv_split_iacc_move(rtx dest, rtx src)` is a local helper for `IACC` doubleword moves. It copies the value in `SImode` subreg chunks so `DImode` values can be transferred into and out of `IACC0` even when the underlying accumulator access is word-oriented.
- `frv_expand_builtin(tree exp, rtx target, rtx subtarget, machine_mode mode, int ignore)` is the `TARGET_EXPAND_BUILTIN` hook registered earlier in the file. It validates target feature availability for FR-V builtins, dispatches special builtins directly, then searches builtin-description arrays and delegates to generic expander helpers.
- `frv_in_small_data_p(const_tree decl)` is the `TARGET_IN_SMALL_DATA_P` hook. It decides whether a variable should be placed in small data based on explicit section name or `-G` size threshold.
- `frv_rtx_costs(rtx x, machine_mode mode, int outer_code, int opno, int *total, bool speed)` is the `TARGET_RTX_COSTS` hook. It supplies rough FR-V operation costs to GCC's RTL optimizers.
- `frv_asm_out_constructor(rtx symbol, int priority)` and `frv_asm_out_destructor(rtx symbol, int priority)` implement constructor/destructor table emission for `TARGET_ASM_CONSTRUCTOR` and `TARGET_ASM_DESTRUCTOR`.
- `frv_struct_value_rtx(tree fntype, int incoming)` is the `TARGET_STRUCT_VALUE_RTX` worker and returns the fixed register used for structure return values.
- `frv_output_dwarf_dtprel(FILE *file, int size, rtx x)` is the `TARGET_ASM_OUTPUT_DWARF_DTPREL` hook. It emits FR-V FDPIC-style DTP-relative TLS relocation syntax for DWARF.

## Control Flow

Builtin expansion starts in `frv_expand_builtin`. The function extracts the callee declaration with `TREE_OPERAND(CALL_EXPR_FN(exp), 0)` and reads the FR-V builtin code via `DECL_MD_FUNCTION_CODE`. It first rejects media builtins when `TARGET_MEDIA` is not active. A feature-gating switch then rejects families that require specific FR-V variants: media rev1 for FR500-only operations, media rev2 for FR400/FR550 operations, FR405/FR450 for integer accumulator and saturating builtins, FR500/FR550 for prefetch, and FR450 for selected media operations.

After feature validation, a second switch handles unique builtins that do not fit the description-table shape. These cases emit no-argument instructions, accumulator clear/read/write patterns, `MDPACKH`, and special `IACC` register moves. The `IACCreadll` and `IACCsetll` cases use `frv_split_iacc_move` to split `DImode` transfers into `SImode` subreg moves; the singleword forms either return the accumulator argument directly or emit one forced-register move.

If no unique case matches, `frv_expand_builtin` performs ordered linear scans over the builtin description tables: `bdesc_set`, `bdesc_1arg`, `bdesc_2arg`, `bdesc_cut`, `bdesc_2argimm`, `bdesc_void2arg`, `bdesc_void3arg`, `bdesc_voidacc`, `bdesc_int_void2arg`, `bdesc_prefetches`, `bdesc_loads`, and `bdesc_stores`. The first row whose `code` equals the builtin function code is dispatched to the corresponding expander helper with that row's `icode`. If no entry matches, the hook returns `0`.

The load/store expanders implement a two-phase sequence for I/O builtins. The real load or store is emitted as a volatile memory move so GCC sees the data transfer, then an explicit generated instruction pattern is emitted with a copied memory reference, an address cookie, and either `FRV_IO_READ` or `FRV_IO_WRITE`. Both paths set `cfun->machine->has_membar_p`, which is later consumed outside this chunk when deciding whether the function needs memory-barrier handling.

The small-data hook first rejects non-variable and artificial declarations, then treats explicit `.sdata*` and `.sbss*` sections as small data and all other explicit sections as not small data. For declarations without explicit sections, it computes `int_size_in_bytes(TREE_TYPE(decl))` and accepts positive sizes up to `g_switch_value`.

The cost hook gives accepted memory addresses zero additional cost when the containing expression is a `MEM`, assigns cheap costs to 12-bit integer constants, assigns two-insn costs to larger constants and symbolic constants, gives integer arithmetic mode-dependent costs, treats `SImode` multiply as cheaper than wider multiply, makes division/modulo expensive, and returns `false` for expressions it does not model.

Constructor/destructor emission switches to the appropriate section, aligns to pointer size, and either emits an FDPIC integer using `frv_assemble_integer` or emits non-FDPIC `.picptr` syntax with `assemble_integer_with_op`. TLS DWARF DTPREL emission asserts a 4-byte relocation, writes `tlsmoff(...)`, and offsets the expression by `TLS_BIAS` so the target's implicit biasing cancels out in the emitted relocation.

## State

The most important mutable target state in this chunk is `cfun->machine->has_membar_p`, set by both volatile I/O load and store builtin expansion. That flag records that the current function has emitted FR-V memory-barrier-related builtin instructions.

`frv_expand_builtin` reads target option state through macros such as `TARGET_MEDIA`, `TARGET_MEDIA_REV1`, `TARGET_MEDIA_REV2`, `TARGET_FR405_BUILTINS`, `TARGET_FR500_FR550_BUILTINS`, `TARGET_MEDIA_FR450`, and `TARGET_ACC_8`. These booleans determine whether a builtin is available and which accumulator-clear-all pattern is emitted.

The builtin dispatcher depends on static builtin-description arrays declared earlier in the same source file. Each row maps a front-end-visible `FRV_BUILTIN_*` code to a generated machine-description `CODE_FOR_*` instruction code and to one generic expander family.

Temporary RTL state is created with `gen_reg_rtx`, `force_reg`, `simplify_gen_subreg`, `copy_rtx`, `GEN_INT`, and `GEN_FCN`. `frv_expand_mdpackh_builtin` deliberately emits clobbers for the two `DImode` temporaries because only halfword subregs are initialized before the machine pattern consumes them.

The small-data hook reads declaration state from `TREE_CODE`, `DECL_ARTIFICIAL`, `DECL_SECTION_NAME`, `TREE_TYPE`, and the global `g_switch_value`. The constructor/destructor hooks use global section handles `ctors_section` and `dtors_section`. `frv_struct_value_rtx` encodes ABI state by always returning `FRV_STRUCT_VALUE_REGNUM` in `Pmode`. `TLS_BIAS` is a local constant set to `2048 - 16` and is used only by the DWARF DTPREL hook.

## Dependencies

This chunk depends on earlier FR-V builtin setup in the same file: builtin enum values, builtin type declarations, `def_builtin` registrations, builtin-description table contents, and helper implementations such as `frv_read_argument`, `frv_io_address_cookie`, `frv_volatile_memref`, `frv_legitimize_target`, `frv_legitimize_argument`, `frv_int_to_acc`, `frv_read_iacc_argument`, `frv_expand_set_builtin`, `frv_expand_unop_builtin`, `frv_expand_binop_builtin`, `frv_expand_cut_builtin`, `frv_expand_binopimm_builtin`, `frv_expand_voidbinop_builtin`, `frv_expand_voidtriop_builtin`, `frv_expand_voidaccop_builtin`, `frv_expand_int_void2arg`, and `frv_expand_prefetches`.

It also depends on generated machine-description artifacts: `enum insn_code`, `insn_data[icode].operand[*].mode`, `CODE_FOR_*` values, and `GEN_FCN(icode)` pattern constructors. The generated `gt-frv.h` include at the end supplies GCC garbage-collection metadata for GTY-marked state declared earlier in the file.

GCC middle-end and backend APIs used here include tree call/declaration accessors, RTL predicates and constructors, `emit_insn`, `emit_move_insn`, `emit_clobber`, `convert_move`, `COSTS_N_INSNS`, `IN_RANGE`, diagnostics through `error`, section switching, alignment and integer assembly emitters, `output_addr_const`, and `plus_constant`.

The code relies on FR-V target macros and ABI constants such as `FRV_IO_READ`, `FRV_IO_WRITE`, `FRV_STRUCT_VALUE_REGNUM`, `TARGET_FDPIC`, `POINTER_SIZE`, `BITS_PER_UNIT`, and `Pmode`. The semantics of the emitted instructions come from the FR-V `.md` files rather than from this C++ chunk alone.

## Risks And Edge Cases

`frv_expand_load_builtin` begins before this chunk, so the visible signature is partial. Any full-file analysis must reconcile the exact parameter list and comment with the previous chunk. The visible body still shows that `target_mode` is used for fallback result allocation while the memory reference mode comes from the selected insn operand.

The volatile I/O load/store paths emit both a memory move and a generated pattern using a copied memory reference. If the machine pattern constraints, memory mode, or cookie calculation diverge from `frv_volatile_memref`, the compiler could misrepresent ordering, aliasing, or I/O side effects. Forgetting to set `has_membar_p` on new read/write builtins would also create a backend-level ordering bug.

`frv_expand_mdpackh_builtin` writes halfword subregs at byte offsets 2 and 6 in each `DImode` temporary. This is sensitive to FR-V word layout and the machine pattern's operand interpretation. The clobbers are important: removing them could leave the uninitialized high halves appearing live to RTL analysis.

Accumulator builtins depend on `frv_int_to_acc` returning a valid hard accumulator or guard register for compile-time-valid operands. When it returns null, these expanders silently return `NULL_RTX` after any diagnostic emitted by the helper. Any new accumulator builtin must choose the correct operand index when calling `frv_int_to_acc`, because the helper checks the selected pattern operand.

`frv_split_iacc_move` assumes the destination mode size is an integer multiple of `SImode` and that both operands can be addressed through matching `SImode` subregs. That is true for the visible `SImode`/`DImode` IACC uses, but extending it to other modes would need care.

Feature gating in `frv_expand_builtin` is manually maintained. Adding a builtin to an earlier description table without adding the right availability case can expose instructions for unsupported FR-V variants. Conversely, putting a builtin in the wrong gate can reject valid code for a supported chip.

The description-table dispatch is linear and first-match-wins. Duplicate `FRV_BUILTIN_*` codes across tables would route to the earliest table in this ordered sequence, potentially using the wrong expander signature. Missing table entries fall through to `return 0`, which gives the generic builtin machinery little target-specific diagnostic context.

`frv_in_small_data_p` trusts section-name prefixes `.sdata` and `.sbss`. That intentionally matches section families, but it also means any custom section with those prefixes is treated as small data. Size-based placement ignores zero, negative, or unknown sizes and excludes artificial compiler variables.

`frv_rtx_costs` is deliberately coarse and comments one non-`SImode` multiply cost as a guess. Poor costs can affect instruction selection, combine decisions, and address formation, especially if FR-V subtarget variants have different multiply/divide latencies.

Constructor/destructor hooks ignore the `priority` argument. That may be expected for this target's section model, but priority-sensitive initialization ordering must be implemented elsewhere if required. The FDPIC path asserts that `frv_assemble_integer` succeeds; failure is treated as an internal compiler error.

`frv_output_dwarf_dtprel` asserts `size == 4` and emits target-specific `.picptr tlsmoff(...)` syntax. Consumers adding 8-byte DTP-relative DWARF relocations or changing the TLS bias model must update this hook and the surrounding assembler expectations.

## Unresolved Cross-Chunk References

The definition header and opening comment for `frv_expand_load_builtin` are in the previous chunk. The previous chunk also contains most generic builtin expander helpers and the helper functions that validate arguments, convert integer accumulator numbers, create volatile memory refs, and read IACC arguments.

The builtin-description arrays scanned by `frv_expand_builtin` are defined earlier in the file. Full coverage of which public builtin names map to which `FRV_BUILTIN_*` codes and instruction patterns requires that earlier region.

The `TARGET_*` hook macro registrations are earlier in the file, although local searches show this chunk's functions are registered as `TARGET_EXPAND_BUILTIN`, `TARGET_IN_SMALL_DATA_P`, `TARGET_RTX_COSTS`, `TARGET_ASM_CONSTRUCTOR`, `TARGET_ASM_DESTRUCTOR`, `TARGET_STRUCT_VALUE_RTX`, and `TARGET_ASM_OUTPUT_DWARF_DTPREL`.

The later consumers of `cfun->machine->has_membar_p`, the FR-V prologue/epilogue behavior for memory barriers, and any final function-output consequences are outside this chunk.

The FR-V machine-description patterns named by `CODE_FOR_*` and constructed through `GEN_FCN` are outside this C++ file. They are required to understand exact operand constraints, emitted assembly, and whether null patterns can occur for each expander.

No source lines follow this chunk except generated GC metadata inclusion, so there is no continuation of executable hand-written `frv.cc` logic after line 9449.

