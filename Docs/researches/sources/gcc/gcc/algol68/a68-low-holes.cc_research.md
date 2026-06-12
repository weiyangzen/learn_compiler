# Research: sources/gcc/gcc/algol68/a68-low-holes.cc

## Purpose
`a68-low-holes.cc` handles formal holes, the Algol 68 mechanism for binding external symbols directly into generated code. It can expose non-procedure holes as declarations and can synthesize wrapper functions for procedure holes, including special ABI handling for strings.

## Important APIs and data structures
- `get_hole_symbol`: extracts the referenced external symbol from a formal-hole parse subtree and detects `&` address-taking syntax.
- `a68_wrap_formal_var_hole`: creates a declaration for a non-procedure formal hole.
- `a68_wrap_formal_proc_hole`: builds a wrapper function body for procedure-valued holes.
- Uses `PACK(m)` and `SUB(m)` to inspect procedure argument and result modes.
- String arguments/results are expanded into ABI-level pieces: character pointer, length, stride, plus out-parameters for string results.

## Control flow
- `get_hole_symbol` walks the parse subtree until it reaches a `ROW_CHAR_DENOTATION`, strips a leading `&` if present, and normalizes escape sequences with `a68_string_process_breaks`.
- Variable-hole wrapping simply delegates to `a68_make_formal_hole_decl`.
- Procedure-hole wrapping computes the number and types of wrapped arguments, declares an external wrapped function symbol, and announces the wrapper function body to GCC.
- It then synthesizes wrapper parameters one by one; string arguments are decomposed into element pointer, length, and stride using row helpers.
- Result handling has three specialized cases:
- string or ref-to-string results: allocate local result holders, pass their addresses into the wrapped call, then rebuild an Algol row or heap-allocated row.
- `VOID` results: emit call plus empty result.
- ordinary results: return the call value directly.

## Dependencies
- GCC function/type declaration APIs and call construction helpers.
- `a68.h` for parse-tree utilities, hole declaration helpers, function-range helpers, row constructors/allocation, mangled parameter helpers, and multiple accessors for strings.

## Integration points
- Used by declaration/routine lowering when a formal hole appears as an identity or procedure binding.
- Couples front-end `STRING` representation with an external C-style ABI expected by hole targets.
- Wrapper generation plugs into GCC's normal function emission pipeline via `announce_function` and function ranges.

## Risks
- String ABI expansion is manual and nontrivial; any mismatch with the runtime/external symbol convention will corrupt calls.
- Procedure-hole wrappers assume exact correspondence between Algol mode structure and flattened wrapped C function parameters.
- Address-taking is allowed only for variable holes; procedure holes assert that `&` is absent.

## Test/build signals
- Assertions validate that hole kind matches the expected procedure/non-procedure path.
- Successful integration depends on external symbol resolution at link time and on the generated wrapper type matching the external implementation.
- String-return wrappers are the highest-value validation path because they exercise both call ABI expansion and Algol row reconstruction.
