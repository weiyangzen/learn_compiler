# Research: sources/gcc/gcc/rtl-ssa/member-fns.inl

## Purpose
This inline implementation file supplies the public, mostly accessor-style member functions for GCC's RTL SSA model. It turns the opaque node types in `rtl-ssa.h` into a navigable graph: uses and defs can walk linked lists, instructions can move through debug and nondebug streams, blocks and extended basic blocks can expose iterator ranges, and `function_info` can answer common dominance and mutation-preparation queries. The file also contains the inline implementation of `ignore_changing_insns`, so it closes the loop with movement analysis helpers that need to skip in-flight edits.

## Important APIs and data structures
- `access_array_builder::{reserve, quick_push, finish}` build `array_slice<access_info *>` instances on an obstack, which is the storage strategy for compact access lists.
- `use_info`, `def_info`, `set_info`, `clobber_info`, `phi_info`, `def_lookup`, and `use_lookup` expose the linked structure of SSA accesses. The major APIs are predecessor/successor navigation, "first/last" markers stored in tagged union fields, and helpers like `matching_set_or_first_def_of_next_group`.
- `insn_info` provides ordering (`operator<`, `compare_with`), chain navigation (`prev_nondebug_insn`, `next_any_insn`, `last_debug_insn`), access exposure (`defs`, `uses`), note lookup (`find_note<T>`), and cached cost calculation.
- `insn_range_info` models an inclusive range of insertion points with helpers such as `includes`, `clamp_insn_to_range`, and `is_subrange_of`.
- `bb_info`, `ebb_info`, and `function_info` expose iterator ranges for instructions, blocks, EBBS, and per-resource definition streams. `ebb_call_clobbers_info::clobbers` bridges SSA reasoning with ABI call-clobber knowledge.
- `function_info::add_regno_clobber` and `function_info::change_alloc` are the most mutation-oriented helpers here. They allocate change records in an obstack and refine movement ranges when adding a temporary clobber.
- `insn_change` captures the editable view of an instruction: current/new defs and uses, a movement range, cost state, and a deletion flag.

## Control flow
- Most functions are constant-time inline readers over compact linked structures. The file relies heavily on tagged union accessors like `known_first`, `known_second`, and `second_or_null` to distinguish list heads, tails, and neighboring nodes.
- Traversal helpers split debug and nondebug instruction streams deliberately. For example, `insn_info::next_nondebug_insn` skips any attached debug subsequence, while `prev_any_insn` reconstructs a total order when debug instructions are interleaved between real instructions.
- Range and iterator helpers construct half-open iterator pairs over stored sentinel links rather than recomputing CFG relationships.
- `function_info::single_dominating_def` and `is_single_dominating_def` encode a narrow dominance shortcut: the definition must be both first and last for the resource, and hard-register defs must not be exposed to call clobbers.
- `function_info::add_regno_clobber` is the most interesting flow:
  1. Reject duplicate clobbers already present in `change.new_defs`.
  2. Clamp the current instruction into the allowed move range.
  3. Insert a temporary clobber through `insert_temp_clobber`.
  4. Ask `restrict_movement_for_dead_range` to prove the register remains dead across the move.
  5. Commit the new defs and narrowed range only on success.
- `ignore_changing_insns::should_ignore_insn` performs a linear scan over `insn_change` slices and is intended for small batches of edits rather than bulk filtering.

## Dependencies
- Depends on the core RTL SSA type system declared elsewhere, especially `insn_info`, `bb_info`, `ebb_info`, `resource_info`, `def_array`, `use_array`, `array_slice`, `iterator_range`, and the access-search helpers referenced here such as `find_access`, `insert_temp_clobber`, and `restrict_movement_for_dead_range`.
- Uses GCC support infrastructure: obstacks, placement new, `std::forward`, type traits, and checking macros like `gcc_checking_assert`.
- Assumes ABI/call-clobber services through `m_abi->clobbers_reg_p` and hard-register predicates such as `HARD_REGISTER_NUM_P` and `TEST_HARD_REG_BIT`.

## Integration points
- Serves as the inline execution layer for whatever declarations live in `rtl-ssa.h` and related headers. Callers throughout RTL SSA use these methods to navigate def-use chains, build move constraints, and iterate over CFG/EBB structure.
- `movement.h` consumes several of these APIs directly: `insn_range_info`, `insn_change`, `ebb_info::call_clobbers`, `function_info::add_regno_clobber`, and the ignore predicates all depend on the behaviors defined here.
- Passes that mutate RTL SSA state rely on `change_alloc` and `insn_change` to stage edits without heap churn, matching the obstack allocation model used broadly in this subsystem.

## Risks
- The file encodes many invariants implicitly in tagged pointers and "only valid when..." comments. If construction code elsewhere violates those invariants, these inlines will fail via assertions or, in nonchecking builds, mis-navigate lists.
- Debug and nondebug instruction handling is subtle. APIs like `prev_any_insn`, `next_nondebug_insn`, and `last_debug_insn` assume a very specific layout for debug subsequences; stale links would corrupt ordering-sensitive transforms.
- Several helpers optimize for small collections with linear scans (`find_note`, `ignore_changing_insns::should_ignore_insn`). Misuse on large edit batches could create hidden compile-time costs.
- `change_alloc` assumes trivial destructibility and obstack-compatible alignment. New change object types that violate either constraint will fail at compile time.

## Test/build signals
- This file is header-inline code, so the main build signal is broad compile coverage across RTL SSA users.
- No file-local tests are present here, but `sources/gcc/gcc/rtl-tests.cc` exercises foundational RTL data structures that these SSA wrappers ultimately sit on top of.
- The heavy use of `gcc_checking_assert` means checking-enabled builds are especially important for surfacing structural corruption in instruction ordering and note typing.
