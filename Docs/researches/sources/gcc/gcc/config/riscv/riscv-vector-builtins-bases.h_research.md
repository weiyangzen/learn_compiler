# Research: sources/gcc/gcc/config/riscv/riscv-vector-builtins-bases.h

## Purpose
This header is the public registry for RVV builtin base implementations. It does not implement semantics itself; instead it declares the `function_base` singleton pointers that the rest of the RVV builtin generator uses to bind declarative builtin entries to concrete lowering logic.

## Important APIs and Data Structures
- `enum frm_op_type { NO_FRM, HAS_FRM }` is the only local type definition. It classifies whether a builtin family carries an explicit floating-point rounding-mode operand and is consumed by template code in the implementation file.
- `namespace bases` contains `extern const function_base *const ...` declarations for all exported builtin families.
- The declarations span core RVV configuration, scalar/vector load-store families, integer and floating-point ALU operations, tuple helpers, segment helpers, vendor-width helpers, crypto builtins, and BF16-related extensions.
- This header therefore acts as the symbol contract for the singleton objects materialized in `riscv-vector-builtins-bases.cc`.

## Control Flow
- There is no runtime control flow in this header.
- Its practical flow role is compile-time name resolution:
  - source files include the header,
  - the builder layer references `bases::name`,
  - the linker resolves those references to static objects defined in `riscv-vector-builtins-bases.cc`.
- The order of declarations groups related builtin families but does not itself drive behavior.

## Dependencies
- The header assumes the surrounding RVV builtin framework has already made `function_base` visible; it does not include supporting headers itself.
- It depends semantically on `riscv-vector-builtins-bases.cc` to define every declared symbol and on the larger RVV metadata system to use these pointers consistently.
- It is coupled to the naming used in `riscv-vector-builtins-functions.def`, because declarative entries refer to these base names.

## Integration Points
- `riscv-vector-builtins-bases.cc` must define every declaration here via matching singleton exports.
- `riscv-vector-builtins-functions.def` uses base names that are expected to correspond to entries in this namespace.
- `riscv-vector-builtins-shapes.cc` and the broader builtin builder consume `function_base` pointers from this registry when constructing unique and overloaded intrinsic declarations.
- Any new builtin family generally needs synchronized updates in this header, the `.cc` implementation file, and the declarative `.def` inventory.

## Risks
- The main risk is synchronization drift: a declaration without a definition, a definition without a declaration, or a `.def` reference without either.
- Because the file is a flat extern list, typo-level mistakes are easy to introduce and hard to notice by inspection.
- Grouping many extension families in one namespace means feature additions can enlarge the public surface quickly, increasing maintenance cost and merge-conflict probability.
- The header does not encode extension gating, operand forms, or shape semantics; all of that lives elsewhere, so reviewers cannot validate correctness from this file alone.

## Test/Build Signals
- Successful compilation requires `function_base` to be visible before inclusion.
- Successful linkage requires one matching definition for every `extern` symbol listed here.
- Integration health is indicated when declarative builtin generation can resolve every referenced base symbol and when GCC RVV intrinsic tests instantiate the expected families.
- No tests or builds were run during this research task.
