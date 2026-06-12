# Research: sources/gcc/gcc/tree-ssa-address.h

## Purpose
`tree-ssa-address.h` declares the public tree-SSA address manipulation interface used to describe, validate, build, and normalize tree memory references against target addressing modes.

## Important APIs and data structures
- `struct mem_address`
  - Holds decomposed address components: `tree symbol, base, index, step, offset;`
  - This is the central data structure shared across the implementation's address-building and validation helpers.
- Declared APIs:
  - `rtx addr_for_mem_ref (struct mem_address *, addr_space_t, bool);`
  - `rtx addr_for_mem_ref (tree exp, addr_space_t as, bool really_expand);`
  - `void get_address_description (tree, struct mem_address *);`
  - `tree tree_mem_ref_addr (tree, tree);`
  - `bool valid_mem_ref_p (machine_mode, addr_space_t, struct mem_address *, code_helper = ERROR_MARK);`
  - `void move_fixed_address_to_symbol (struct mem_address *, class aff_tree *);`
  - `tree create_mem_ref (gimple_stmt_iterator *, tree, class aff_tree *, tree, tree, tree, bool);`
  - `void copy_ref_info (tree, tree);`
  - `tree maybe_fold_tmr (tree);`
  - `unsigned int preferred_mem_scale_factor (tree base, machine_mode mem_mode, bool speed);`

## Control flow
- The header itself contains no executable logic.
- It defines the call surface for a typical client workflow:
  - decompose a reference with `get_address_description`,
  - validate or inspect legality with `addr_for_mem_ref` / `valid_mem_ref_p`,
  - build new refs with `create_mem_ref`,
  - preserve metadata with `copy_ref_info`,
  - optionally normalize/fold existing target mem refs with `maybe_fold_tmr`,
  - query addressing-cost preferences with `preferred_mem_scale_factor`.

## Dependencies
- Requires GCC tree, RTL, machine mode, address-space, and GIMPLE iterator types to already be visible.
- Forward-declares `class aff_tree` usage in signatures rather than defining it.
- All behavior is implemented in `tree-ssa-address.cc`.

## Integration points
- Serves as the shared header for passes that need target-aware memory reference creation rather than ad hoc tree arithmetic.
- The `mem_address` struct is the interchange representation between tree-level clients and the implementation's legality/cost logic.
- `preferred_mem_scale_factor` and `valid_mem_ref_p` make target addressability concerns available at middle-end time, before backend expansion.

## Risks
- Because this header exposes a low-level interface, misuse is easy: callers can construct `mem_address` instances that are syntactically complete but semantically inconsistent for the target or alias type.
- `create_mem_ref` and `copy_ref_info` are tightly coupled to GCC alias and points-to machinery; treating them as generic tree constructors would miss important metadata expectations.
- Header-only review cannot prove behavioral guarantees for individual APIs; those come from `tree-ssa-address.cc`.

## Test/build signals
- Build-level validation comes from signature consistency with `tree-ssa-address.cc` and callers.
- The `mem_address` field set is minimal and stable enough that mismatched expectations usually surface quickly as compile errors or assertion failures in the implementation.
- Since this is declaration-only, runtime confidence depends on tests that exercise target mem ref formation and legality through the implementation file.
