# Research: sources/gcc/gcc/ada/gcc-interface/ada-tree.h

## Purpose
Defines GNAT’s language-specific tree node storage, flags, slots, and accessor macros on top of GCC’s generic tree representation. This is the core structural contract that lets the Ada front end encode Ada semantics inside GCC trees.

## Important APIs/Data Structures
- `union lang_tree_node`, `struct lang_type`, `struct lang_decl`, and `get_lang_specific`.
- Type flags and slots for fat pointers, modular types, fixed-point types, debug/original packed array links, RM bounds, Ada size, unconstrained-array metadata, null bounds, and template-carrying records.
- Decl flags for elaboration procedures, by-reference semantics, restricted aliasing, readonly-once-elaborated vars, loop params, internal fields, and return-value temporaries.
- Statement macros for `STMT_STMT`, `LOOP_STMT`, `EXIT_STMT`, including loop-position and optimization-hint flags.
- Builtin enum remaps: `BUILT_IN_LIKELY`, `BUILT_IN_UNLIKELY`, `BUILT_IN_RETURN_SLOT`.

## Control Flow
- This header is largely macro-driven. It overlays meaning onto generic GCC fields and lang-specific storage slots.
- Setter macros lazily allocate `lang_decl` or `lang_type` storage when required.
- RM bound accessors intentionally redefine `TYPE_MIN_VALUE`/`TYPE_MAX_VALUE` to distinguish Ada RM semantics from GCC optimizer bounds.

## Dependencies
- GCC core tree infrastructure, garbage collection annotations, `make_tree_vec`, and numerous generic tree macros.
- `ada-tree.def` for the GNAT-specific tree codes referenced here.
- GNAT GCC-interface code that obeys these encodings.

## Integration Points
- Fundamental shared contract for nearly all Ada GCC-interface translation passes.
- Bridges source-language concepts like unconstrained arrays, packed arrays, Taft types, copy-in/copy-out params, and loop pragmas into the GCC middle end.
- Works with builtin definition files to reserve builtin IDs via existing coroutine slots.

## Risks
- Extremely high leverage: incorrect flag/slot reuse can produce silent wrong-code.
- Comments document several intentional field-sharing kludges, especially around dummy/unconstrained-array handling.
- Redefining generic macros like `TYPE_MIN_VALUE` changes assumptions for any consumer including this header.

## Test/Build Signals
- Compiler bootstrap and Ada regression tests are the meaningful signals; unit-style testing is impractical.
- Areas worth watching are debug info, packed arrays, fixed-point arithmetic, by-reference parameter lowering, and loop optimization pragmas.
