# Research: sources/gcc/gcc/config/arc/arc.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_da11a937f3fa_0001: lines 1-9013
- chunk_dd82a32cae0c_0002: lines 9014-11624

## Synthesized Findings

### chunk_da11a937f3fa_0001 lines 1-9013

# Chunk Research: chunk_da11a937f3fa_0001

Source: `sources/gcc/gcc/config/arc/arc.cc`  
Line range: 1-9013

## Scope

This chunk covers the opening 9,013 lines of GCC's ARC target implementation. It includes the file prologue and includes, target hook declarations and assignments, ARC-specific attributes, option override and CPU setup, register-class initialization, condition-code selection, ABI argument and return handling, stack frame/prologue/epilogue generation, PIC/TLS address handling, builtin registration and expansion, thunk emission, machine reorg for loops and hazards, small-data handling, local assembly output helpers, and the beginning of `arc_output_addsi`.

The chunk is not a complete source file. The requested range stops inside `arc_output_addsi` immediately after the first 16-bit add/sub forms and at the start of the 32-bit addsi selection path. The rest of `arc_output_addsi` and many later ARC helpers live after line 9013.

## APIs And Entry Points

The visible code installs many GCC target hooks through `TARGET_*` macros before including `target-def.h`. Important hooks defined in this chunk include `arc_override_options`, `arc_conditional_register_usage`, `arc_comp_type_attributes`, `arc_file_start`, `arc_internal_label`, `arc_rtx_costs`, `arc_address_cost`, `arc_encode_section_info`, builtin hooks, MI thunk output, sibling-call eligibility, `arc_reorg`, small-data classification, vector-mode hooks, doloop hooks, secondary reload, hard-reg mode hooks, argument hooks, constant/address legitimacy hooks, frame-pointer hooks, and register/memory move-cost hooks.

The chunk also exposes non-static functions used from ARC machine descriptions or other target files: `arc_secondary_reload_conv`, `make_pass_arc_predicate_delay_insns`, `arc_short_comparison_p`, `arc_select_cc_mode`, `arc_preferred_reload_class`, `gen_compare_reg`, `arc_double_limm_p`, `arc_expand_prologue`, `arc_expand_epilogue`, `arc_check_multi`, `arc_eh_return_address_location`, `arc_pre_reload_split`, `output_shift_loop`, `arc_split_ashl`, `arc_split_ashr`, `arc_split_lshr`, `arc_split_rotl`, `arc_split_rotr`, `arc_print_operand`, `arc_print_operand_address`, `arc_final_prescan_insn`, `arc_initial_elimination_offset`, `arc_file_end`, `arc_legitimate_pic_addr_p`, `arc_raw_symbolic_reference_mentioned_p`, `arc_legitimate_constant_p`, `check_if_valid_regno_const`, `arc_is_longcall_p`, `arc_is_shortcall_p`, `arc_store_addr_hazard_p`, `arc_hazard`, `valid_brcc_with_delay_p`, `compact_sda_memory_operand`, and `arc_asm_output_aligned_decl_local`.

Attribute handlers in this chunk define ARC-specific source-level contracts for `interrupt`, `naked`, `jli_fixed`, `secure_call`, `uncached`, and `aux`, while type attributes such as `long_call`, `medium_call`, `short_call`, and `jli_always` are also registered.

## Control Flow

Startup and option processing flow through `arc_override_options`, which selects the default CPU, derives `arc_cpu_string`, parses deferred ARC options such as `-mirq-ctrl-saved=` and `-mrgf-banked-regs=`, records user-overridden registers, validates CPU feature options via `arc-options.def`, derives implied target flags, sets tuning and size defaults, disables unsupported PIC/delay-slot combinations, and calls `arc_init`. `arc_init` computes multiply costs, rejects invalid FPX/FPU option combinations, warns about unsupported PIC on ARC600-family cores, initializes register tables, and configures operand punctuation.

Compilation then uses the hook layer to classify registers and modes, validate addresses/constants, select condition-code modes, expand comparisons, emit prologues/epilogues, print operands, and run machine reorganization. The prologue path computes a cached `arc_frame_info`, decides whether link/frame/extension registers need saving, chooses ordinary store/load sequences versus `enter`/`leave` or millicode thunks, emits ISR auto-save DWARF notes when needed, saves ZOL/FPX/accumulator state, allocates the remaining stack frame, and ends with a blockage. The epilogue reverses these steps, restores special state first for interrupts where required, handles EH-return stack adjustment, and emits `rtie` or normal return.

Late RTL flow is centered on `arc_reorg`. It marks reorg state, computes basic-block data, runs the hardware-loop rewrite, inserts hazard workaround nops, scans JLI calls, pads returns, and then repeatedly tries to fuse compare-plus-branch pairs into BRcc-style branches while branch lengths are known. It frees instruction-address data before leaving and clears `arc_reorg_in_progress`.

Hardware-loop control uses `arc_can_use_doloop_p`, `arc_invalid_within_doloop`, and the `arc_doloop_hooks` callbacks. `hwloop_optimize` rejects non-innermost, multi-entry, call/asm-containing, too-long, empty, or iterator-conflicting loops, may copy the iterator into `LP_COUNT`, emits `arc_lp`, labels the loop end, and marks the final loop instruction against delay-slot use. `hwloop_fail` lowers failed loop-end patterns to `dbnz`, `lp_count` test, or ordinary decrement-and-branch code.

Builtin expansion first handles special builtins such as `nop`, `rtie`, `sync`, `brk`, `swi`, `sleep`, `clri`, `aligned`, and old/ARCv2 SIMD DMA/vector operations with custom operand checks. Regular builtins are described by `builtins.def`, registered in `arc_init_builtins`, validated against generated insn predicates and constraints, and emitted through `apply_GEN_FCN`.

## State And Invariants

Global target state in this chunk includes `arc_cpu_string`, `arc_selected_cpu`, `arc_jli_sections`, `overrideregs`, `irq_ctrl_saved`, `rgf_banked_register_count`, `arc_punct_chars`, `arc_hard_regno_modes`, `arc_mode_class`, `arc_regno_reg_class`, `arc_tls_symbol`, `output_scaled`, `output_sdata`, and `arc_reorg_in_progress`.

Per-function ARC state is carried by `machine_function`, especially `fn_type`, `frame_info`, and `arc_reorg_started`. `arc_compute_function_type` caches normal/naked/interrupt/FIRQ/ILINK classification from attributes. `arc_compute_frame_size` caches stack layout only after reload completion and records total, locals, outgoing args, pretend args, saved-register bytes, extra link/fp bytes, save mask, millicode range, and return-address-save requirement.

Important invariants include:

- ARC stack sizes are `ARC_STACK_ALIGN`ed and `arc_compute_frame_size` asserts the final total is aligned.
- `gmask` excludes special handling for stack pointer, link register, and hard frame pointer; those are saved/restored through separate decisions.
- Interrupt and fast-interrupt functions may rely on hardware/IRQ auto-save and must not duplicate saves for automatically saved registers.
- `enter`/`leave` and millicode save/restore only apply to contiguous register ranges starting at r13, with stricter limits for each mechanism.
- `arc_legitimate_address_p` intentionally treats most mode-dependent base-plus-offset addresses as legitimate and uses secondary reload for QI/HI large-offset cases instead of globally declaring them mode-dependent.
- Small-data addressing rejects weak, readonly, volatile-cache-sensitive, uncached, and aux variables.
- JLI section emission is accumulated in `arc_jli_sections` and serialized at file end.
- Operand printing uses transient globals `output_scaled` and `output_sdata`; callers must leave them reset after scaled/sdata address output.

## Dependencies

This chunk depends heavily on GCC middle-end and RTL infrastructure from the included headers: `target.h`, `rtl.h`, `tree.h`, `df.h`, `emit-rtl.h`, `recog.h`, `calls.h`, `output.h`, `reload.h`, `cfgrtl.h`, `tree-pass.h`, `builtins.h`, `rtl-iter.h`, `hw-doloop.h`, and `targhooks.h`.

ARC-specific dependencies include generated or neighboring target definitions such as register numbers, predicates, constraints, CPU tables, target flags, attributes, and insn emitters from ARC headers and machine descriptions. Visible examples include `arc_cpu_types`, `arc-options.def`, `builtins.def`, `gen_*` functions, `CODE_FOR_*` insn codes, `TARGET_*` feature macros, ARC register constants such as `LP_COUNT`, `CC_REG`, `R40_REG`, `ARC_FIRST_SIMD_VR_REG`, and predicates/constraints such as `RTX_OK_FOR_BASE_P`, `compact_register_operand`, `brcc_nolimm_operator`, and `satisfies_constraint_*`.

Assembler-facing dependencies include ARC relocation suffixes and section names: `@gotpc`, `@gotoff`, `@pcl`, `@plt`, TLS suffixes, `.jlitab`, `.sbss`, `.cmem*`, `.cpu`, and `.arc_attribute` tags. Runtime/library dependencies include `__tls_get_addr` and millicode save/restore thunks implied by generated RTL patterns.

## Risks

The highest-risk area is stack frame generation. Prologue, epilogue, DWARF CFA notes, interrupt auto-save behavior, EH return, millicode, `enter`/`leave`, FPX auxiliary registers, zero-overhead loop state, and accumulator state all interact through the same frame-size accounting. A local change can compile but still break unwinding, interrupt return, exception redirection, or stack restoration.

PIC/TLS and symbol handling are also fragile. `arc_legitimate_constant_p`, `arc_legitimate_pic_addr_p`, `arc_legitimize_pic_address`, `arc_legitimize_tls_address`, `arc_output_pic_addr_const`, and operand/address printing must agree on the exact `UNSPEC` wrappers and relocation suffixes. Mismatches can produce invalid assembly or illegal constant-pool uses.

Machine reorg relies on instruction lengths, `REG_DEAD` notes, CC liveness, delay-slot state, and architecture-specific hazards. The BRcc fusion loop mutates and deletes compare/branch insns while re-running branch shortening; stale notes or over-aggressive fusion can cause out-of-range branches, wrong condition-code use, or missed hardware erratum nops.

Register-class setup is architecture-sensitive. ARCv1/v2, RF16, HS 64-bit datapath, DPFP, SIMD, multiply-extension registers, and accumulator registers all rewrite fixed/call-used flags and mode masks. Incorrect availability can lead to invalid register allocation or assembler names.

The chunk boundary itself is a risk for research consumers: line 9013 cuts off `arc_output_addsi` before its 32-bit, long-immediate, conditional, and length-only cases. Any conclusion about addsi emission is incomplete without the following chunk.

## Unresolved Cross-Chunk References

The continuation after line 9013 completes `arc_output_addsi` and defines the helpers that follow it, including conditional commutative output, memory copy expansion, aux/uncached/TLS move preparation, instruction-length adjustment, predicate-delay pass execution, address legitimation/delegitimation completion, split move logic, label alignment, epilogue-use hooks, reload address handling, atomics, JLI/secure/uncached/aux attribute implementations, anchor and substitution hooks, register allocation ordering, memory move cost, constant splitting, return-insn eligibility, instruction cost, libm error hooks, final target-hook assignments, `targetm`, and `gt-arc.h`.

Several functions are declared or referenced before their visible definitions in this chunk or later chunks. Examples visible here include `arc_handle_jli_attribute`, `arc_handle_secure_attribute`, `arc_handle_uncached_attribute`, `arc_handle_aux_attribute`, `arc_is_jli_call_p`, `arc_is_secure_call_p`, `arc_is_uncached_mem_p`, `arc_dwarf_register_span`, `arc_no_speculation_in_delay_slots_p`, `arc_register_priority`, `arc_spill_class`, `arc_use_by_pieces_infrastructure_p`, `arc_memory_move_cost`, and `arc_insn_cost`.

The implementation also relies on generated machine-description code and ARC target headers not present in this chunk. To fully validate behavior, cross-reference the ARC `.md` patterns that call these helpers, the target macros defining registers and ABI constants, `arc-options.def`, `builtins.def`, and later target-hook assignments near the end of the file.


### chunk_dd82a32cae0c_0002 lines 9014-11624

# Chunk Research: chunk_dd82a32cae0c_0002

Source: `sources/gcc/gcc/config/arc/arc.cc`
Line range: 9014-11624

## Scope

This chunk starts inside the final selection logic of `arc_output_addsi` and then covers the rest of the ARC backend implementation file through `targetm` initialization and `gt-arc.h` inclusion. The visible code handles instruction template selection, move and memory-copy expansion, ARC delay-slot and length adjustments, address legitimization, machine-function setup, millicode validation, 64-bit and double-register move splitting, control-flow alignment/following hooks, reload address repair, atomic operation expansion, compact memory predicates, ARC-specific attributes, LDD/STD peephole operand validation, register allocation order, immediate-splitting helpers, cost hooks, libm error hooks, and final target hook bindings.

The first 45 lines are a partial function body: local variables and macros for `arc_output_addsi` are defined before line 9014. The surrounding context shows that it is choosing between 16-bit, 32-bit, scaled add/sub, and long-immediate add/sub output templates.

## APIs And Entry Points

Visible externally declared or pattern-facing functions in this chunk:

- `arc_output_commutative_cond_exec(rtx *operands, bool output_p)`: emits or sizes conditionalized commutative operations, delegating `PLUS` to `arc_output_addsi`.
- `arc_expand_cpymem(rtx *operands)`: expands small constant-size block moves with latency-aware interleaving of loads and delayed stores.
- `prepare_move_operands(rtx *operands, machine_mode mode)`: common move expander helper for scalar integer, floating, DI, and SIMD move patterns.
- `arc_output_libcall(const char *fname)`: returns an ARC assembler template for local libcall branches/jumps.
- `disi_highpart(rtx in)`, `gen_acc1()`, `gen_acc2()`: construct endian-aware subregister or accumulator register RTX values.
- `arc_adjust_insn_length(rtx_insn *insn, int len, bool)`: length-adjustment hook support, including pad-return and ARC600 hazards.
- `arc_write_ext_corereg(rtx insn)`: detects writes to ARC600 extension core registers.
- `arc_branch_size_unknown_p()`: reports unknown branch sizes during `arc_reorg` speed-oriented estimates.
- `arc_init_expanders()`: installs ARC machine-function allocation.
- `arc_check_millicode(rtx op, int offset, int load_p)`: validates store/load multiple millicode call RTL.
- `split_subsi(rtx *operands)`: computes split forms for constant subtracts with operand mismatch.
- `arc_split_move_p(rtx *operands)` and `arc_split_move(rtx *operands)`: decide and perform 64-bit/vector/DF move splitting.
- `arc_short_long(rtx_insn *insn, const char *s_tmpl, const char *l_tmpl)`: selects short or long output templates after short-instruction verification.
- `arc_regno_use_in(unsigned int regno, rtx x)`: recursive register-use search.
- `arc_label_align(rtx_insn *label)` and `arc_text_label(rtx_insn *label)`: label alignment and executable-label predicates.
- `arc_epilogue_uses(int regno)` and `arc_eh_uses(int regno)`: liveness hooks for epilogues and exception handling.
- `arc_legitimize_reload_address(rtx *p, machine_mode mode, int opnum, int itype)`: reload-time address decomposition.
- `arc_expand_compare_and_swap(rtx operands[])`, `arc_split_compare_and_swap(rtx operands[])`, and `arc_expand_atomic_op(...)`: atomic compare/exchange and read-modify-write expansion.
- `compact_memory_operand_p(rtx op, machine_mode mode, bool av2short, bool scaled)`: predicate backing compact memory constraints.
- `arc_is_jli_call_p(rtx pat)` and `arc_is_secure_call_p(rtx pat)`: call-attribute classification helpers.
- `arc_is_uncached_mem_p(rtx pat)`: detects memory accesses to `uncached`-qualified data.
- `gen_operands_ldd_std(rtx *operands, bool load, bool commute)`: peephole2 helper for forming LDD/STD pairs.
- `arc_adjust_reg_alloc_order()`: switches allocation order under `optimize_size`.
- `arc_split_ior(rtx *operands)`, `arc_check_ior_const(HOST_WIDE_INT)`, `arc_split_mov_const(rtx *operands)`, `arc_check_mov_const(HOST_WIDE_INT)`: immediate-constant splitting predicates and emitters.
- `arc_can_use_return_insn()`: null-epilogue return predicate.
- `arc_gen_unlikely_cbranch(enum rtx_code, machine_mode, rtx)`: emits an unlikely conditional branch from a CC register.

Static target-hook or pass helpers defined here include `force_offsettable`, `arc_get_aux_arg`, `arc_asm_insn_p`, `conditionalize_nonjump`, `arc_predicate_delay_insns`, address legitimization/delegitimization helpers, `arc_init_machine_status`, `arc_process_double_reg_moves`, `arc_can_follow_jump`, `arc_register_priority`, `arc_spill_class`, `arc_use_by_pieces_infrastructure_p`, atomic barrier helpers, `emit_unlikely_jump`, `arc_expand_compare_and_swap_qh`, `arc_no_speculation_in_delay_slots_p`, `arc_dwarf_register_span`, attribute handlers, anchor/substitution hooks, LDD/STD validators, `arc_memory_move_cost`, `arc_insn_cost`, and `arc_libm_function_max_error`.

## Control Flow And Behavior

The visible tail of `arc_output_addsi` first tries 32-bit add/sub encodings without long immediates. It handles operand commutation when the destination matches operand 2, special-cases `0x80000000` as `bxor` bit 31, prefers straight `add`/`sub` over scaled add/sub when constants fit, then tries `add1`/`add2`/`add3` or `sub1`/`sub2`/`sub3` when shifting avoids a long immediate. If no short or normal form fits, it returns length 6 for a 16-bit opcode with LIMM or length 8 for a full 32-bit opcode with LIMM.

`arc_output_commutative_cond_exec` switches on the RTL code in `operands[3]`. It recognizes constant masks for `AND`, `IOR`, and `XOR` and emits specialized `bmsk`, `bmskn`, `bclr`, `bic`, `bset`, or `bxor` templates. Otherwise it uses the generic `%O3.%d5` conditional form. Length is 4 for specialized, register, or short-immediate cases and 8 when a long immediate is needed.

`arc_expand_cpymem` only handles constant-size copies. It estimates the number of pieces by alignment and `TARGET_LL64`, rejects larger copies depending on `optimize_size`, upgrades aligned LL64 copies to 8-byte pieces, and iterates through load/store pieces. It delays each store through a two-slot `store[]` buffer so a following load can be scheduled before the previous store. `force_offsettable` keeps source/destination addresses in a form where the current piece offset remains legal, either by copying to a register or modifying a reused address register.

`prepare_move_operands` has several early exits. For SImode aux-register memory it emits volatile `VUNSPEC_ARC_SR` or `VUNSPEC_ARC_LR` instead of normal memory moves, using `arc_get_aux_arg` to materialize numeric `aux` attributes. For `uncached` memory it emits volatile `VUNSPEC_ARC_STDI` or `VUNSPEC_ARC_LDDI`, returning `false` for memory-to-memory uncached loads so the caller can finish the destination store. It then handles TLS symbol references, PIC legitimization, illegal store addresses, constants that are not legitimate ARC constants, memory-to-memory moves, and constants unacceptable for store immediates.

Instruction-length and delay-slot logic is split between `arc_adjust_insn_length`, `conditionalize_nonjump`, and `arc_predicate_delay_insns`. Length adjustment pads certain returns under `TARGET_PAD_RETURN`, accounts for ARC600 extension-core-register hazards against the next real instruction, and re-extracts constraints afterward. The delay-slot pass scans `SEQUENCE` patterns containing annulled branches, derives or reverses the branch condition based on whether the delay instruction is from the target path, wraps the delay pattern in `COND_EXEC`, and adds `REG_FRAME_RELATED_EXPR` notes for frame-related annulled slots so DWARF code can still understand the original frame operation.

Address logic appears in three places. `arc_legitimize_address_0` rewrites large symbol/register plus constant offsets by forcing an adjusted base register and leaving a smaller residual offset, or forces non-function symbols into registers. `arc_delegitimize_address_0` strips ARC GOT and GOTOFFPC `UNSPEC` wrappers, preserving plus offsets. `arc_legitimize_reload_address` performs a reload-specific split of large base+constant addresses into a pushed base reload and a legal residual offset, and recognizes the complex form it previously created so it can be reloaded again.

Machine and prologue/epilogue helpers include `arc_init_machine_status`, which allocates zeroed `machine_function` state and initializes `fn_type`, `arc_check_millicode`, which validates fixed stack-pointer offset sequences for register save/restore millicode, and `arc_epilogue_uses`, which keeps the thread pointer, return address registers, and interrupt-restore registers live through epilogues. `arc_can_use_return_insn` allows return-insn use only after reload, with zero frame size, and outside interrupt functions.

Move splitting has several special cases. `arc_process_double_reg_moves` handles DPFP double-register moves by emitting LR/SR-style unspec sequences or `gen_dexcl_2op` depending on whether the double register is source or destination and whether LR/SR is disabled. `arc_split_move_p` avoids splitting when LL64 LDD/STD or QMACW vector moves can handle the value. `arc_split_move` handles constant vectors, auto-increment/decrement memory addresses, subword extraction, and overlap-driven ordering to avoid clobbering a source half before it is consumed.

Atomic expansion is based on ARC exclusive load/store operations and explicit memory barriers. `arc_expand_compare_and_swap` either emits the SImode primitive and booleanizes `CC_Zmode`, or delegates QI/HI operations to `arc_expand_compare_and_swap_qh`. The QI/HI path aligns the address down to a word, computes the byte/halfword bit offset with endian adjustment, masks old/new values into the containing word, invokes the SImode CAS primitive, and for strong CAS loops until the containing word is stable or the store succeeds. `arc_split_compare_and_swap` expands the SImode primitive into load-exclusive, compare, unlikely branch on mismatch, store-exclusive, and an optional retry loop for strong CAS. `arc_expand_atomic_op` uses a similar exclusive loop for fetch-and-op forms and supports a special `NOT` expansion as `~(before & val)`.

`compact_memory_operand_p` implements the addressing constraints for ARCompact 16-bit and ARCv2 code-density memory forms. It rejects non-memory, volatile `.di`-style accesses when volatile-cache support is absent, uncached memory, and modes wider than a word. It accepts compact register bases, stack pointer bases for some sizes, compact register+register forms, register+constant forms with size-dependent unsigned ranges and alignment, and optionally scaled multiply+register forms.

Attribute handling in this chunk validates ARC-specific function/type/variable attributes. `jli` requires ARCv2 and an integer argument, while `arc_is_jli_call_p` accepts public function symbols with `jli_always`, `jli_fixed`, or the global `TARGET_JLI_ALWAYS` policy. `secure_call` requires ARC EM and an integer argument, while `arc_is_secure_call_p` checks the function type attribute. `uncached` is type-only and has ignored arguments; `arc_is_uncached_mem_p` checks `MEM_EXPR`, `MEM_REF`, variables, and component-reference chains for `uncached` type attributes. `aux` applies to variables, accepts integer arguments, and also adds an `aux` type attribute to pointer-typed variables.

LDD/STD peephole formation is guarded by `mem_ok_for_ldd_std`, `operands_ok_ldd_std`, and `gen_operands_ldd_std`. The memory operands must have no side effects, must be valid DImode addresses, must be base plus constant offsets from the same base register, and must be separated by exactly four bytes. After reload, destination/source register pairs must be even/adjacent and must not include `PCL_REG`. Load formation rejects RAW and WAW hazards and may commute register operands when requested.

Constant-immediate splitters optimize size by replacing long-immediate operations with short instruction sequences. `arc_split_ior` emits an initial low-six-bit OR when useful, then up to three single-bit OR/BSET-style operations. `arc_check_ior_const` mirrors the profitable masks. `arc_split_mov_const` chooses among ARCv2 rotate/shift patterns, move-plus-shift, single-bit rotate, and `-1` plus mask patterns. `arc_check_mov_const` is the corresponding constraint predicate and excludes ordinary signed 12-bit constants that already fit.

Cost and final target-hook logic closes the file. `arc_memory_move_cost` returns a small fixed cost for word and LL64 doubleword moves and scales larger moves by bytes. `arc_insn_cost` uses machine attributes when available, length for size optimization, higher cost for speed-oriented loads/stores, and falls back to RTL/set costs with a two-insn floor. `arc_libm_function_max_error` delegates to glibc-specific values when `OPTION_GLIBC` is active, with local DF `sin`/`cos` error tweaks and rounding-math adjustment. The chunk finally binds several hooks, including symbol anchors, constant alignment, memory-equivalence substitution, trampolines, speculation-safe value, register/memory move cost, instruction cost, libm max error, and documentation name before defining `targetm`.

## State And Data

Important mutable or global state touched here:

- `current_output_insn`, instruction attributes, and `output_asm_insn` are used by instruction output/length helpers.
- RTL emission state is mutated through `emit_insn`, `emit_move_insn`, `emit_jump_insn`, `emit_label`, `validate_change`, `apply_change_group`, and `push_reload`.
- `cfun->machine->frame_info`, `reload_completed`, `reload_in_progress`, `epilogue_completed`, `arc_reorg_in_progress`, `optimize_size`, `flag_pic`, `flag_rounding_math`, and ARC target feature macros drive many decisions.
- `reg_alloc_order` is reset from `REG_ALLOC_ORDER` and partially overwritten by `size_alloc_order` during size optimization.
- `MEM_VOLATILE_P`, memory alias sets, and copied memory attributes are preserved or set when building special memory RTL.
- Attribute handlers mutate `*no_add_attrs` and, for pointer-typed `aux` variables, mutate `TYPE_ATTRIBUTES`.
- `targetm` hook macros are configured at the end of the file, relying on static functions defined in this and earlier chunks.

## Dependencies

This chunk depends heavily on GCC RTL, reload, recog, target hook, and tree APIs: `rtx`, `rtx_insn`, `tree`, `machine_mode`, `gen_rtx_*`, `GEN_INT`, `XEXP`, `XVECEXP`, `REGNO`, `MEM_EXPR`, `TYPE_ATTRIBUTES`, `lookup_attribute`, `memory_address_p`, `arc_legitimate_address_p`, `recog_memoized`, `get_attr_type`, `get_attr_length`, `get_attr_cost`, and the `emit_*` family.

ARC-specific dependencies include register numbers and predicates such as `STACK_POINTER_REGNUM`, `RETURN_ADDR_REGNUM`, `CC_REG`, `PCL_REG`, `arc_tp_regno`, `COMPACT_GP_REG_P`, `SP_REG_P`, `REGNO_PTR_FRAME_P`, `arc_check_short_reg_p`, `arc_return_address_register`, `arc_compute_function_type`, `ARC_INTERRUPT_P`, and many target feature macros (`TARGET_LL64`, `TARGET_ARC600`, `TARGET_V2`, `TARGET_CODE_DENSITY`, `TARGET_DPFP`, `TARGET_DPFP_DISABLE_LRSR`, `TARGET_PLUS_QMACW`, `TARGET_BARREL_SHIFTER`, `TARGET_SWAP`, `TARGET_JLI_ALWAYS`, `TARGET_EM`, and others).

Machine-description dependencies are visible through generated functions and unspec codes: `gen_add2_insn`, `gen_atomic_compare_and_swapsi_1`, `gen_arc_load_exclusivesi`, `gen_arc_store_exclusivesi`, `gen_memory_barrier`, `gen_dexcl_2op`, `VUNSPEC_ARC_SR`, `VUNSPEC_ARC_LR`, `VUNSPEC_ARC_STDI`, `VUNSPEC_ARC_LDDI`, `VUNSPEC_ARC_LR_HIGH`, `ARC_UNSPEC_GOT`, and `ARC_UNSPEC_GOTOFFPC`. Pattern references in `arc.md`, `atomic.md`, `simdext.md`, and `constraints.md` call several of these functions directly.

## Risks And Edge Cases

- The line range starts mid-function, so any standalone analysis of `arc_output_addsi` must include the preceding definitions of `match`, `match2`, `intval`, `short_p`, `ret`, and the `ADDSI_OUTPUT*` macros.
- `arc_get_aux_arg` assumes `MEM_EXPR (pat)` is non-null before calling `TREE_CODE`; callers currently gate it through aux-memory detection, but malformed or synthetic MEMs could be risky if that invariant changes.
- `prepare_move_operands` uses `force_reg(mode, XEXP(operands[1], 0))` for illegitimate constants. That assumes the constant form has a meaningful first expression operand; cross-check with allowed constant RTX forms if new constants are introduced.
- The disabled temporary reuse in `arc_expand_cpymem` (`if (0 && tmpx[i] ...)`) documents a register-pressure concern but intentionally never fires; changing it affects scheduler/register-pressure tradeoffs.
- `arc_predicate_delay_insns` relies on strict `SEQUENCE` shape and branch `IF_THEN_ELSE` form, then aborts if `apply_change_group` fails. Any future delay-slot representation changes must update this pass.
- Several atomic paths rely on CC state immediately after generated exclusive-store/CAS patterns. Machine-description changes that alter CC clobber/set semantics would break boolean result and retry logic.
- `arc_split_mov_const` and `arc_check_mov_const` both call `__builtin_ffs(ival)` in conditions that are intended only for nonzero values. Existing earlier predicates may prevent zero from reaching these paths, but the function itself does not guard zero before that expression.
- `gen_operands_ldd_std` mutates the operand array by swapping register and memory operands and by replacing subregs with their underlying regs. Peephole callers must treat the array as rewritten on success and sometimes after failed commute attempts.
- Attribute handlers have `FIXME` comments for missing range checks on integer arguments for `jli`, `secure`, and `aux`.
- `arc_cannot_substitute_mem_equiv_p` unconditionally disables substitution, which is safe but pessimistic; any relaxation would need a complete address-legality proof.

## Unresolved Cross-Chunk References

- The beginning of `arc_output_addsi` is before this chunk and is needed for complete instruction-size and short-form selection semantics.
- Earlier target hook macro definitions bind many static functions defined here (`arc_legitimize_address`, `arc_delegitimize_address`, `arc_can_follow_jump`, `arc_no_speculation_in_delay_slots_p`, `arc_register_priority`, `arc_spill_class`, `arc_dwarf_register_span`, and others). This chunk only shows the final hook overrides near EOF.
- The pass wrapper for `arc_predicate_delay_insns` is declared and constructed earlier in `arc.cc`; this chunk contains only the pass body.
- Register constants, target feature variables, constraint predicates, and generated `gen_*` functions are defined in ARC headers, generated files, and `.md` files outside this range.
- Correctness of atomic expansion depends on `atomic.md` patterns for `atomic_compare_and_swapsi_1`, `arc_load_exclusivesi`, and `arc_store_exclusivesi`.
- The semantics of aux, uncached, jli, and secure attributes depend on the attribute table definitions earlier in `arc.cc`.
- Final generated GC/root metadata enters through `#include "gt-arc.h"`, whose generated content is outside this source slice.

