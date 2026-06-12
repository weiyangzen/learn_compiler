# Research: sources/gcc/gcc/d/d-frontend.cc

## Purpose
This file implements a small set of backend-specific interfaces consumed directly by the D frontend: builtin classification/evaluation, TypeInfo type materialization, and object-file emission entry.

## Important APIs/data structures
- `isBuiltin(FuncDeclaration *fd)`: discovers and caches whether a function is a compiler intrinsic/builtin.
- `eval_builtin(Loc loc, FuncDeclaration *fd, Expressions *arguments)`: evaluates a builtin call during CTFE if GCC can fold it to a constant.
- `getTypeInfoType(Loc loc, Type *type, Scope *sc)`: ensures TypeInfo support exists for a type and returns the TypeInfo type.
- `toObjFile(Dsymbol *ds, bool)`: requests backend declaration-tree construction for a symbol.

## Control flow
`isBuiltin()` returns the cached builtin classification if present, otherwise asks `maybe_set_intrinsic()` to mark the declaration. `eval_builtin()` verifies the callee is a GCC builtin or intrinsic, builds a call tree with `d_build_call()`, folds it, and if folding produced a non-call constant tree it converts that constant back to a frontend expression using `d_eval_constant_expression()`. `getTypeInfoType()` enforces TypeInfo availability and triggers creation before returning `type->vtinfo->type`. `toObjFile()` simply delegates to `build_decl_tree()`.

## Dependencies
- DMD AST/scope classes from `dmd/aggregate.h`, `dmd/declaration.h`, `dmd/expression.h`, `dmd/module.h`, `dmd/mtype.h`, and `dmd/scope.h`.
- GCC folding helpers from `tree.h`, `fold-const.h`, and `diagnostic.h`.
- Local backend glue from `d-tree.h` and runtime allocation helpers from `d-frontend.h`.

## Integration points
- Called by the DMD frontend through backend hooks rather than GCC lang hooks.
- Uses builtin machinery from `d-builtins.cc` and call-building logic from `d-codegen.cc`.
- `toObjFile()` is part of the bridge from semantic ASTs to backend declaration emission.

## Risks
- Builtin CTFE only succeeds when GCC folds to a simple constant tree and `d_eval_constant_expression()` can reconstruct a D expression.
- `eval_builtin()` assumes the frontend has already verified builtin suitability; invalid states trigger assertions.

## Test/build signals
- CTFE tests involving intrinsics and builtins, plus TypeInfo generation in semantic/codegen phases, are the main signals for this file.
- Object emission paths reaching `build_decl_tree()` demonstrate the frontend/backend bridge is intact.
