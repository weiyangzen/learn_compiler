# Research: sources/gcc/gcc/d/d-compiler.cc

## Purpose
This file implements the `Compiler` interface expected by the DMD frontend. In the GCC D frontend, that interface is used for CTFE reinterpret-casts, special processing of parsed modules, and deciding whether imported modules should be compiled.

## Important APIs/data structures
- `Compiler::paintAsType(UnionExp *, Expression *expr, Type *type)`: reinterprets constant values as another type using GCC constant encoding/decoding.
- `Compiler::onParseModule(Module *m)`: performs special handling when modules such as `object` or `gcc.builtins` are parsed, and registers ordinary modules for builtin scanning.
- `Compiler::onImport(Module *m)`: decides whether an imported module should also be compiled and tracks accepted imports in `compiledImports`.
- Uses DMD `Module`, `ModuleDeclaration`, `Expression`, `Type`, and global frontend flags like `includeImports`.

## Control flow
`paintAsType()` lowers a constant D expression to a GCC constant tree, serializes it into a raw byte buffer with `native_encode_expr`, then reinterprets the bytes as the destination GCC type using `native_interpret_expr`. For static arrays it temporarily reinterprets through a vector type, then converts the result back into an array literal expression.

`onParseModule()` runs after parsing each imported module. It recognizes the root `object` module and calls `create_tinfo_types()`, recognizes `gcc.builtins` and calls `d_build_builtins_module()`, and otherwise queues modules for builtin symbol scanning through `d_add_builtin_module()` when builtins are enabled.

`onImport()` filters imports based on frontend settings and module package names. Runtime/library packages such as `core`, `std`, `gcc`, `etc`, and bare `object` are excluded from compile-import mode; eligible D/C imports are queued in `compiledImports`.

## Dependencies
- DMD compiler-side interfaces from `dmd/compiler.h`, `dmd/module.h`, `dmd/expression.h`, `dmd/mtype.h`, and `dmd/errors.h`.
- GCC tree constant folding and native encode/decode helpers from `tree.h` and `fold-const.h`.
- Local backend glue from `d-tree.h`, including helpers like `build_integer_cst`, `build_float_cst`, `build_ctype`, `d_eval_constant_expression`, and builtin module hooks.

## Integration points
- Invoked by the DMD frontend through the `Compiler` singleton/interface rather than directly from GCC lang hooks.
- Collaborates with `d-builtins.cc` for `gcc.builtins` module construction and builtin scanning.
- Feeds extra modules into semantic pass 3 in `d_parse_file()` via the global `compiledImports` list.

## Risks
- `paintAsType()` assumes the source expression is already a constant and supports only integral, floating, and array-literal inputs; unsupported forms hit `gcc_unreachable()`.
- Byte reinterpretation depends on backend type sizes/modes matching frontend expectations; target-specific mismatches would surface as wrong CTFE values.
- Import filtering is package-name based and intentionally heuristic; changes in runtime package organization could affect compile-import coverage.

## Test/build signals
- CTFE tests for `__traits`, reinterpret casts, and vector/static-array punning exercise `paintAsType()`.
- Import compilation behavior is visible through verbose `compileimport` messages and whether imported user modules reach semantic3/codegen.
- Special imports `object` and `gcc.builtins` are fundamental startup signals; failures there block most real D compilation.
