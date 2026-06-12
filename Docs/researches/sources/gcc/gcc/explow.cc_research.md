# Research: sources/gcc/gcc/explow.cc

## Purpose
`explow.cc` provides low-level RTL expansion helpers for address arithmetic, register forcing, mode promotion, stack pointer adjustment, dynamic stack allocation, stack probing, and return-value location queries. It is a utility layer used by the expander and backend-facing code to turn semantically valid expressions into target-valid RTL sequences.

## Important APIs/data structures
- Constant/address manipulation:
  - `trunc_int_for_mode` for scalar and `poly_int64`
  - `plus_constant`
  - `eliminate_constant_term`
  - `convert_memory_address_addr_space[_1]`
  - `memory_address_addr_space`
  - `validize_mem`, `use_anchored_address`
- Register forcing/copying:
  - `copy_to_reg`, `copy_addr_to_reg`, `copy_to_mode_reg`
  - `force_reg`, `force_subreg`, `force_lowpart_subreg`, `force_highpart_subreg`
  - `force_not_mem`, `copy_to_suggested_reg`
- Mode promotion:
  - `promote_function_mode`
  - `promote_mode`
  - `promote_decl_mode`
  - `promote_ssa_mode`
- Stack adjustment and stack save/restore:
  - `adjust_stack`, `anti_adjust_stack`
  - `emit_stack_save`, `emit_stack_restore`
  - `update_nonlocal_goto_save_area`, `record_new_stack_level`
- Dynamic stack allocation/probing:
  - `align_dynamic_address`
  - `get_dynamic_stack_size`
  - `allocate_dynamic_stack_space`
  - `get_dynamic_stack_base`
  - `emit_stack_probe`, `probe_stack_range`
  - `compute_stack_clash_protection_loop_data`
  - `emit_stack_clash_protection_probe_loop_start`
  - `emit_stack_clash_protection_probe_loop_end`
  - `anti_adjust_stack_and_probe_stack_clash`
  - `anti_adjust_stack_and_probe`
- Call result helpers:
  - `hard_function_value`
  - `hard_libcall_value`
  - `rtx_to_tree_code`
- Local state:
  - `suppress_reg_args_size` alters note emission during stack probing/allocation.
  - `stack_check_libfunc` allows a frontend/runtime to override stack checking.

## Control flow
- Address canonicalization:
  - `plus_constant` recursively folds constants into RTL sums, preserving `CONST` wrappers when needed and handling constant-pool memory specially.
  - `memory_address_addr_space` converts to the target address mode, breaks out memory refs for CSE, tries target-specific legitimation, isolates constant terms when profitable, and finally forces a valid address into a register if necessary.
  - `validize_mem` and `use_anchored_address` finish memory operands by rewriting them to anchored or legal addresses.
- Register forcing:
  - `copy_to_*` and `force_reg` emit moves or `force_operand` sequences and annotate constant/pointer properties for later optimizers.
  - `force_subreg` attempts a direct subreg, temporarily copying to a new register if necessary and rolling back emitted insns if the subreg is still impossible.
- Promotion:
  - `promote_function_mode` delegates ABI-sensitive promotions to `targetm.calls.promote_function_mode`.
  - `promote_mode`, `promote_decl_mode`, and `promote_ssa_mode` select storage or SSA modes while respecting front-end type signedness and target macros such as `PROMOTE_MODE`.
- Stack management:
  - `adjust_stack_1` is the shared primitive for stack pointer arithmetic and note emission.
  - `emit_stack_save` / `emit_stack_restore` use target hooks when present, otherwise materialize plain moves around `stack_pointer_rtx`.
  - `record_new_stack_level` updates both nonlocal-goto and SjLj bookkeeping after dynamic stack changes.
- Dynamic allocation:
  - `get_dynamic_stack_size` normalizes size mode, accounts for alignment holes, updates stack-usage accounting, and rounds to the preferred stack boundary.
  - `allocate_dynamic_stack_space` handles zero-sized requests, stack-usage tracking, split-stack fallback allocation, optional stack limit checks, optional stack checking or stack-clash probing, final pointer alignment, and bookkeeping updates.
- Stack probing:
  - `probe_stack_range` emits either a runtime check call, a target-specific `check_stack` insn, inline constant probes, or a variable-sized probe loop.
  - Stack-clash helpers compute loop parameters, emit loop scaffolding, and probe every interval of a dynamic allocation without relying on prologue probes.

## Dependencies
- Included headers show this file depends on core RTL expansion support (`rtl.h`, `emit-rtl.h`, `optabs.h`, `expmed.h`, `recog.h`, `expr.h`, `dojump.h`), type/layout information (`tree.h`, `stor-layout.h`, `langhooks.h`), exception integration (`except.h`), target hooks (`target.h`, `tm_p.h`, `common/common-target.h`), and output support.
- Many behaviors are controlled by target hooks or macros:
  - address-space pointer/address modes
  - `legitimize_address`
  - stack save/restore/allocate/probe/check patterns
  - ABI promotion hooks
  - split-stack and stack-clash parameters
- The file also assumes ambient compiler state in `cfun`, `crtl`, stack usage globals, and pending stack-adjust machinery.

## Integration points
- `except.cc` directly relies on helpers here for EH context address arithmetic and register materialization.
- Front-end and middle-end expansion code use these helpers to obtain legal RTL operands before instruction selection.
- Backend hooks plug into nearly every major path:
  - address conversion and legitimation
  - stack save/restore
  - stack allocation and probing
  - function/libcall value placement
- `record_new_stack_level` is the bridge from generic stack allocation code to nonlocal-goto and SjLj exception state maintenance.

## Risks
- Address legality is target-specific and this file makes aggressive rewrites. A bad target hook or a missed `memory_address_addr_space_p` recheck can produce invalid RTL late in expansion.
- Stack allocation code mixes ABI alignment, stack checking, split-stack handling, and stack-clash protection. The interactions are complex and easy to regress.
- `force_subreg` may emit speculative insns and then delete them; incorrect assumptions about side effects would be dangerous.
- Stack-usage accounting is intentionally conservative in several paths, especially for repeated dynamic allocations. Consumers of `-fstack-usage` style data must understand that unbounded flags can be set even when some paths are bounded.
- Probing code depends on precise interval arithmetic and wrap-safe loop conditions. Off-by-one or wrong-probe-offset bugs would have correctness and security impact.

## Test/build signals
- Assertion coverage is heavy: the file uses `gcc_assert` to validate modes, target-provided bit-int info, stack probing assumptions, and target hook expansion success.
- It contains explicit dump output in `compute_stack_clash_protection_loop_data`, making stack-clash code generation testable through dump-file matching.
- Distinct code paths are gated by configuration flags such as `flag_stack_check`, `flag_stack_clash_protection`, `flag_split_stack`, `flag_section_anchors`, and `POINTERS_EXTEND_UNSIGNED`; build coverage needs variation across targets and options.
- The inclusion of `gt-explow.h` indicates GC-aware state lives here and must remain consistent with GCC's generated GTY machinery.
