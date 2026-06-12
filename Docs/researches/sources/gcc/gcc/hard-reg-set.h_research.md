# Research: sources/gcc/gcc/hard-reg-set.h

## Purpose
Defines GCC's core hard-register bitset representation and helper APIs. The file abstracts whether a register set fits in one host word or requires an array, then layers common set algebra, bit twiddling, iteration, and target-wide hard-register metadata on top.

## Important APIs/data structures
- `HARD_REG_ELT_TYPE`, `HARD_REG_SET`, `const_hard_reg_set`: primary register-set types, with either scalar or struct-backed storage depending on `FIRST_PSEUDO_REGISTER`.
- `hard_reg_set_container`: wrapper used when clients need to refer to register sets without exposing the concrete representation.
- Bit macros/functions: `SET_HARD_REG_BIT`, `CLEAR_HARD_REG_BIT`, `TEST_HARD_REG_BIT`, `CLEAR_HARD_REG_SET`, `SET_HARD_REG_SET`, `hard_reg_set_subset_p`, `hard_reg_set_intersect_p`, `hard_reg_set_empty_p`, `hard_reg_set_popcount`, `hard_reg_set_first_diff`.
- Iteration support: `hard_reg_set_iterator`, `hard_reg_set_iter_init`, `hard_reg_set_iter_set`, `hard_reg_set_iter_next`, `EXECUTE_IF_SET_IN_HARD_REG_SET`.
- Global/target state: `global_regs`, `global_reg_set`, `target_hard_regs`, `default_target_hard_regs`, `this_target_hard_regs`, and accessor macros like `fixed_reg_set`, `accessible_reg_set`, `reg_class_contents`, `regs_invalidated_by_call`.
- `simplifiable_subregs_hasher`: hash descriptor for caching subreg simplification information in `target_hard_regs::x_simplifiable_subregs`.

## Control flow
The file is almost entirely inline and macro-based. Compile-time branching selects either a single-word implementation or a multiword struct implementation. Set queries reduce over words, `hard_reg_set_first_diff` finds the first differing register with sign information for ordering, and iterator helpers walk word-by-word using `ctz_hwi` to skip directly to set bits.

## Dependencies
- Includes `array-traits.h`.
- Relies on host integer helpers from `hwint.h` such as `popcount_hwi` and `ctz_hwi`.
- Uses GCC target concepts such as `FIRST_PSEUDO_REGISTER`, `N_REG_CLASSES`, `reg_class`, `machine_mode`, `targetm`, and RTL register numbering macros.
- Uses `hash_table`/`nofree_ptr_hash`-style hashing infrastructure for simplifiable subreg caches.

## Integration points
- Widely used by register allocation, reload/LRA, calling-convention analysis, CFG/DF liveness, and target descriptions.
- `target_hard_regs` centralizes per-target register-class membership, allocation order, fixed/call-used classification, and subreg simplification cache state.
- `REG_CAN_CHANGE_MODE_P` and `call_used_or_fixed_reg_p` bridge low-level set data to target hooks and allocator decisions.

## Risks
- Representation-sensitive code assumes callers respect the scalar-vs-array abstraction; bypassing helpers can break on large-register targets.
- `SET_HARD_REG_SET` initializes all bits, including bits above `FIRST_PSEUDO_REGISTER`; iteration guards against out-of-range register numbers, but ad hoc consumers must be careful.
- Accessor macros expose mutable global target state, so misuse can create hard-to-trace cross-pass coupling.
- Iterator and diff logic depend on correct host bit-width macros and `ctz_hwi` semantics.

## Test/build signals
- No selftests live in this file.
- Build-time behavior is guarded by target configuration macros such as `FIRST_PSEUDO_REGISTER` and `SWITCHABLE_TARGET`, so portability is validated mainly through normal compiler builds across targets.
