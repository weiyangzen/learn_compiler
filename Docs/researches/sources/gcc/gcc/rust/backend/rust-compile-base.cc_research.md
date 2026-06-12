# Research: sources/gcc/gcc/rust/backend/rust-compile-base.cc

## Purpose
This implementation provides the shared lowering machinery behind Rust HIR-to-GCC translation. It handles function declaration setup, Rust attribute interpretation, ABI annotation, constant-expression compilation, function body emission, method resolution, and a large portion of coercion/adjustment infrastructure.

## Important APIs/Data Structures
- Function setup: `setup_fndecl`, `setup_abi_options`, `compile_function`, and `compile_function_body`.
- Constant support: `compile_constant_expr`, `query_compile_const_expr`, `compile_constant_item`, and `named_constant_expression`.
- Attribute handlers: inline, cold, must-use, link-section, deprecated, no-mangle, and proc-macro variants.
- Address/value helpers: `mark_addressable`, `address_expression`, `indirect_expression`, and `unit_expression`.
- Method/trait resolution: `resolve_method_address` plus trait-item and impl probing through resolver data structures.

## Control Flow
- `compile_function()` is the main path: compile the TyTy function type, choose/mangle the symbol name, create the backend `FUNCTION_DECL`, register it in `Context`, lower parameters, create the function block and return slot, then lower the body and attach the final `BIND_EXPR` to `DECL_SAVED_TREE`.
- `compile_constant_item()` builds a synthetic constexpr function around the constant expression, folds a call to it, applies coercions, then wraps the folded result in a named `CONST_DECL`.
- Attribute handling runs inside `setup_fndecl()`, which scans outer attributes and delegates to specialized handlers that mutate GCC declaration flags or attributes.
- `resolve_method_address()` first tries normal item lookup, then trait-item lookup, then impl probing and monomorphization to find the callable definition for method calls and overloaded operators.

## Dependencies
- Pulls in most core backend support: statement/expression/type/param compilers, constexpr support, attributes, resolver path probing, trait utilities, and GCC tree helpers.
- Uses resolver and type-checker state from `Context`, including canonical paths, associated trait impls, substitutions, and adjustment data.
- Relies on GCC facilities such as `decl_attributes`, `build_decl`, `fold_expr`, `maybe_save_constexpr_fundef`, and tree flag fields.

## Integration Points
- Nearly every lowering unit depends on this file through `HIRCompileBase`.
- `CompileItem`, `CompileTraitItem`, `CompileExpr`, and `CompileExternItem` all route function or constant creation through these helpers.
- Proc-macro collection hooks feed data back into `Context` for later compilation-unit processing.

## Risks
- Multiple code paths rely on `rust_assert` for semantic invariants; malformed or partially analyzed HIR can still crash compilation instead of recovering.
- The attribute handlers are selective and hand-written, so unsupported or evolving Rust attributes require explicit maintenance.
- Method resolution falls back through several resolver structures and includes comments about eventually returning `error_mark_node` instead of asserting, which signals unresolved edge cases.
- There are open `TODO`/`FIXME` points around derive parsing assumptions, trait-item default resolution, and other semantic shortcuts.

## Test/Build Signals
- Rich diagnostic emission is built in: `rust_error_at`, `rust_warning_at`, and specific Rust error codes are used for malformed attributes and unsupported states.
- The file writes constexpr functions and ABI attributes into GCC trees, so failures often appear in middle-end validation or later code generation rather than at the Rust AST layer.
- Comments referencing existing torture tests and frontend issues indicate that regression coverage exists, but many complex branches still depend on broader integration tests.
