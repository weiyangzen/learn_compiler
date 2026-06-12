# Research: sources/gcc/gcc/m2/gm2-gcc/m2decl.cc

## Purpose
`m2decl.cc` builds GCC declaration nodes for the gm2 front end. It covers variables, constants, parameters, functions, string literals, integer constants, and module-constructor metadata needed for generated code and runtime scaffolding.

## Important APIs/data structures
- Declaration builders:
  - `m2decl_DeclareKnownVariable`
  - `m2decl_DeclareKnownConstant`
  - `m2decl_BuildParameterDeclaration`
  - `m2decl_BuildStartFunctionDeclaration`
  - `m2decl_BuildEndFunctionDeclaration`
- Literal helpers:
  - `m2decl_BuildConstLiteralNumber`
  - `m2decl_BuildCStringConstant`
  - `m2decl_BuildStringConstant`
  - `m2decl_BuildStringConstantType`
  - `m2decl_BuildIntegerConstant`
  - `m2decl_BuildPtrToTypeString`
- Constructor/scaffolding helpers:
  - `m2decl_BuildModuleCtor`
  - `m2decl_DeclareModuleCtor`
- Stateful data:
  - `current_function_decl` from GCC.
  - `param_type_list` and `param_list`, static GTY-managed accumulators used while assembling a function declaration.

## Control flow
- Function declaration assembly is two-phase:
  1. `m2decl_BuildStartFunctionDeclaration` resets parameter accumulators and inserts `void_type_node` unless the function is variadic.
  2. Repeated calls to `m2decl_BuildParameterDeclaration` append `PARM_DECL`s and parameter types.
  3. `m2decl_BuildEndFunctionDeclaration` constructs the `FUNCTION_DECL`, wires arguments and result decls, sets visibility/storage flags, pushes the declaration, and hands it to `rest_of_decl_compilation`.
- `m2decl_DeclareKnownVariable` normalizes the type, creates a `VAR_DECL`, stamps source location and linkage properties, optionally installs an initializer, pushes it into the current block, verifies resolved storage size, and emits a `DECL_EXPR`.
- `m2decl_BuildConstLiteralNumber` short-circuits overly large literals through `m2expr_OverflowZType`, then parses into `widest_int`, converts to gm2 ZTYPE, and remembers the constant through `m2block_RememberConstant`.

## Dependencies
- GCC declaration and type machinery from `gcc-consolidation.h`.
- gm2 subsystems:
  - `m2assert` for location assertions.
  - `m2block` for scope and statement-list insertion.
  - `m2expr` for constant parsing and overflow checks.
  - `m2tree`/`m2type` for type normalization and canonical types.
  - `m2convert` for pointer/string initialization helpers.
- Generated GTY support via `gt-m2-m2decl.h`.

## Integration points
- This file is foundational for most front-end code generation: any module creating functions, globals, constants, or string objects routes through it.
- Exception setup in `m2except.cc` depends on its function-declaration builders to declare runtime entry points.
- Module initialization scaffolding relies on `m2decl_BuildModuleCtor` and `m2decl_DeclareModuleCtor`.

## Risks
- `param_type_list` and `param_list` are mutable module globals; incorrect call ordering will leak parameter state across declarations.
- The disabled `#if 0` M2LINK helpers show that some intended scaffolding APIs are declared in headers but not compiled here.
- `m2decl_BuildPtrToTypeString` returns a raw string literal for non-empty strings but converts integer zero for null/empty input, so callers must tolerate dual initialization forms.

## Test/build signals
- No dedicated tests are present.
- Build signals include use of GCC GTY markup and `rest_of_decl_compilation`, which place this code directly inside GCC’s garbage-collected front-end pipeline.
- Useful regression targets would be parameter-order preservation, temporary-variable flags (`DECL_ARTIFICIAL`, `DECL_IGNORED_P`, `DECL_NAMELESS`), and constant-literal overflow diagnostics.
