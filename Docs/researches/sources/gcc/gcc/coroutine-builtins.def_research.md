# Research: sources/gcc/gcc/coroutine-builtins.def

## Purpose

`coroutine-builtins.def` is a definition-list file that registers the externally visible coroutine builtins GCC exposes to C++ coroutine library implementations. It is not executable code by itself; instead it is included under different macro definitions to generate builtin metadata.

## Important APIs and Data Structures

- `DEF_BUILTIN_STUB (BEGIN_COROUTINE_BUILTINS, ...)` and `DEF_BUILTIN_STUB (END_COROUTINE_BUILTINS, ...)` bracket the coroutine builtin range.
- `DEF_COROUTINE_BUILTIN` entries define four builtins:
  - `BUILT_IN_CORO_PROMISE`
  - `BUILT_IN_CORO_RESUME`
  - `BUILT_IN_CORO_DESTROY`
  - `BUILT_IN_CORO_DONE`
- Each entry couples a symbolic enum, user-visible name fragment, builtin type signature such as `BT_FN_VOID_PTR`, and attribute list such as `ATTR_NULL` or `ATTR_CONST_NOTHROW_LEAF_LIST`.

The key "data structure" here is the macro table itself: the including file decides whether these rows become enums, builtin tables, docs, or declarations.

## Control Flow

There is no runtime control flow. The file participates in preprocessor-time control flow by assuming the includer has defined `DEF_BUILTIN_STUB` and `DEF_COROUTINE_BUILTIN`. Inclusion walks the rows top to bottom, first emitting a begin stub, then the actual coroutine builtins, then the end stub.

The order matters because it defines the builtin range consumed elsewhere. The bracketing comments explicitly state that the begin and end sentinels must remain around the real builtin entries.

## Dependencies

- Depends on the builtin-definition framework that supplies `DEF_BUILTIN_STUB`, `DEF_COROUTINE_BUILTIN`, type codes like `BT_FN_PTR_PTR_CONST_SIZE_BOOL`, and attribute lists.
- Semantically coupled to coroutine lowering code that recognizes `BUILT_IN_CORO_*` identifiers, especially `coroutine-passes.cc`.

## Integration Points

- The standard library coroutine header implementation uses these builtins as its ABI-facing hooks into GCC-generated coroutine frames.
- `coroutine-passes.cc` lowers calls to these builtins into direct frame-pointer arithmetic, indirect calls through frame slots, and resume/done tests.
- Because this is a `.def` file, it integrates with GCC's broader builtin-generation machinery rather than with one direct caller.

## Risks

- Reordering or renaming entries can break the builtin range or desynchronize enum values expected by lowering code.
- Type signature mistakes would not look dramatic in this file but would miscompile callers or reject valid builtin use later.
- Attribute choices matter: for example, marking a builtin as side-effect free influences DCE and call folding.

## Test/Build Signals

- Validation is mostly indirect through successful builtin-table generation and coroutine frontend/lowering tests.
- The file's comments document the required includer macros, so build failures from missing macro definitions are an immediate signal of misuse.
- Runtime-facing coverage comes from coroutine library and lowering tests that exercise `promise`, `resume`, `destroy`, and `done`.
