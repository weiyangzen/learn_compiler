# Research: sources/gcc/gcc/config/rx/rx.cc

## Purpose
`rx.cc` is the main GCC target implementation file for the Renesas RX backend. It supplies the executable logic behind the RX target hooks: address legality and rewriting, calling convention decisions, prologue/epilogue and stack layout support, assembler emission helpers, builtin expansion, condition-code handling, small-data/PID section policy, trampoline generation, and several target-specific optimization helpers.

## Important APIs/Data Structures
- Static target state:
  - `rx_gp_base_regnum_val`, `rx_pid_base_regnum_val`: lazily validated base-register assignments for small-data and PID addressing.
  - `rx_num_interrupt_regs`: affects register reservation for interrupt support.
  - `warned_decls` / `decl_chain`: tracks functions already warned about multiple `fast_interrupt` handlers.
- Addressing helpers:
  - `rx_decl_for_addr`, `rx_pid_data_operand`, `rx_small_data_operand`, `rx_legitimize_address`, `rx_is_legitimate_address`, `rx_is_restricted_memory_address`, `rx_mode_dependent_address_p`.
  - `enum pid_type` models whether an address is not PID, already encoded for PID, or should be rewritten into PID form.
- ABI/calling convention helpers:
  - `rx_round_up`, `rx_function_arg_size`, `rx_function_arg`, `rx_function_arg_advance`, `rx_function_arg_boundary`, `rx_function_value`, `rx_promote_function_mode`, `rx_return_in_memory`, `rx_struct_value_rtx`, `rx_return_in_msb`.
- Function-attribute and register-usage helpers:
  - `has_func_attr`, `is_fast_interrupt_func`, `is_interrupt_func`, `is_naked_func`, `rx_conditional_register_usage`, `rx_set_current_function`.
- Stack/prologue support:
  - `rx_get_stack_layout`, `rx_emit_stack_pushm`, `gen_rx_store_vector`, `mark_frame_related`, `add_pop_cfi_notes`, `gen_safe_add`, `push_regs`.
- Section and data placement:
  - `rx_in_small_data`, `rx_select_rtx_section`, `rx_select_section`.
- Builtin machinery:
  - `enum rx_builtin`, `rx_builtins[]`, `rx_init_builtins`, `rx_builtin_decl`, `rx_expand_builtin` and several helpers such as `rx_expand_builtin_mvtc`, `rx_expand_builtin_round`, `valid_psw_flag`.
- Control-code and compare handling:
  - `flags_from_mode`, `flags_from_code`, `mode_from_flags`, `rx_cc_modes_compatible`, `rx_select_cc_mode`, `rx_split_cbranch`, `rx_match_ccmode`.
- Misc backend utilities:
  - `rx_adjust_insn_length`, `rx_ok_to_inline`, `rx_enable_lra`, `rx_atomic_sequence`, `rx_fuse_in_memory_bitop`, `rx_hard_regno_nregs`, `rx_hard_regno_mode_ok`, `rx_modes_tieable_p`, `rx_c_mode_for_floating_type`, `rx_split_double_move`, `rx_relax_double_operands`.
- Integration endpoint:
  - `struct gcc_target targetm = TARGET_INITIALIZER;` binds the file’s implementations to GCC target hooks via the `TARGET_*` macro assignments at the end of the file.

## Control Flow
- GCC initializes the RX target and resolves `TARGET_*` hook macros to functions in this file.
- Address formation flows through `rx_is_legitimate_address`; when an address is not directly legal, `rx_legitimize_address` may rewrite PID references or normalize nested `PLUS` forms.
- During argument lowering, `rx_function_arg` and `rx_function_arg_advance` walk cumulative argument state, assigning up to four word-sized argument registers and spilling the rest to the stack.
- Before compiling each function, `rx_set_current_function` checks attributes such as `fast_interrupt`, toggles `use_fixed_regs`, and may call `target_reinit` to rebuild register masks.
- Prologue/epilogue generation queries `rx_get_stack_layout`, which decides which registers to save, whether to prefer `PUSHM` over individual pushes, and how large the frame and outgoing-argument areas should be.
- Builtin compilation starts in `rx_init_builtins`, which registers names and signatures, and later reaches `rx_expand_builtin`, which dispatches each builtin to instruction generators like `gen_mvtc`, `gen_lrintsf2`, or `gen_wait`.
- Assembly output paths use helpers such as `rx_print_operand_address`, trampoline emission routines, constructor/destructor section emitters, and instruction-length adjustment logic.
- Small-data, read-only, and PID placement decisions are applied through `rx_in_small_data`, `rx_select_rtx_section`, and `rx_select_section`.

## Dependencies
- Includes many core GCC backend headers such as `rtl.h`, `tree.h`, `emit-rtl.h`, `calls.h`, `expr.h`, `opts.h`, `builtins.h`, and `target-def.h`.
- Consumes GCC target infrastructure:
  - RTL constructors like `gen_rtx_REG`, `gen_rtx_PLUS`, `gen_rtx_COMPARE`.
  - Expansion/emission helpers like `emit_insn`, `emit_move_insn`, `force_reg`, `expand_normal`.
  - Tree/type helpers like `TYPE_MODE`, `AGGREGATE_TYPE_P`, `lookup_attribute`, `int_size_in_bytes`.
  - CFG/dataflow state like `cfun`, `crtl`, `df_regs_ever_live_p`, register notes, and optimization flags.
- Depends on machine-description generated entry points such as `gen_mvtc`, `gen_mvfc`, `gen_stack_pushm`, `gen_brk`, `gen_wait`, and many others.
- Includes generated GC metadata via `gt-rx.h`.

## Integration Points
- Provides the behavioral implementation for many hooks declared in `rx.h`, including:
  - `TARGET_LEGITIMATE_ADDRESS_P`
  - `TARGET_FUNCTION_ARG`
  - `TARGET_FUNCTION_VALUE`
  - `TARGET_ASM_SELECT_SECTION`
  - `TARGET_INIT_BUILTINS`
  - `TARGET_EXPAND_BUILTIN`
  - `TARGET_OPTION_OVERRIDE`
  - `TARGET_ASM_TRAMPOLINE_TEMPLATE`
  - `TARGET_CC_MODES_COMPATIBLE`
- Bridges front-end builtin calls like `__builtin_rx_mvtc` and `__builtin_rx_round` to RX RTL patterns.
- Shapes ABI-visible behavior for interrupt handlers, naked functions, return-value conventions, and stack layout.
- Coordinates with assembler syntax mode (`TARGET_AS100_SYNTAX`) and memory-model options like PID and small-data.

## Risks
- The file is broad and highly stateful; subtle changes can affect unrelated codegen paths because many hooks share global target state.
- `rx_set_current_function` changes fixed/call-used register masks dynamically; mistakes here can corrupt allocation across interrupt and non-interrupt functions.
- PID/small-data addressing has multiple special cases and mode restrictions; invalid rewrites could break reload, constant handling, or section-relative accesses.
- Several comments note architectural or implementation caveats:
  - memory-to-memory copy support is disabled pending reload fixes,
  - attribute validation is incomplete,
  - FPU mode forces `-ffinite-math-only`,
  - push/save heuristics are explicitly heuristic rather than proven optimal.
- Builtin expansion rejects or warns on unsupported constants and CPU combinations; backend/frontend mismatch here would surface as failed expansions or silently altered codegen.

## Test/Build Signals
- The file is guarded with many `gcc_assert`, `gcc_unreachable`, and `gcc_checking_assert` checks, indicating heavy reliance on internal invariants during checked builds.
- Hook registration at the bottom is the primary build signal: if signatures drift from GCC’s target API, this file will fail to compile.
- Builtin support, compare-mode logic, and address legality are all compile-time integration surfaces that would typically be exercised by target-specific GCC tests, especially for:
  - interrupt/naked attributes,
  - `-mpid` and `-msmall-data-limit`,
  - RX builtin calls,
  - prologue/epilogue generation,
  - FPU vs non-FPU option changes.

