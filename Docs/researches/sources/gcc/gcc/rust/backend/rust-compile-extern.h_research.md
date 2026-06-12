# Research: sources/gcc/gcc/rust/backend/rust-compile-extern.h

## Purpose
This header defines `CompileExternItem`, the lowering visitor for items inside Rust `extern` blocks: external statics, external functions, and external types.

## Important APIs/Data Structures
- `CompileExternItem::compile()` is the public entrypoint.
- `visit(HIR::ExternalStaticItem&)` declares backend global variables for imported statics.
- `visit(HIR::ExternalFunctionItem&)` handles imported functions, including special handling for `extern "rust-intrinsic"` functions.
- `get_link_name()` extracts `#[link_name = "..."]` overrides from attributes.

## Control Flow
- The visitor checks caches first to avoid duplicate declarations.
- For external statics, it resolves the type, picks the symbol name, creates an external global variable, caches it, and returns a variable expression.
- For external functions, it resolves the function type, substitutes concrete instantiations if needed, reuses cached declarations when available, then either delegates to intrinsic compilation or creates a backend function declaration with declaration-only flags and ABI attributes.
- `ExternalTypeItem` currently emits an unsupported-feature diagnostic.

## Dependencies
- Inherits from `HIRCompileBase` and uses `Intrinsics`, `TyTyResolveCompile`, diagnostics, HIR external-item declarations, and attribute helpers.
- Uses GCC `tree` and backend declaration constructors.

## Integration Points
- `CompileItem::visit(HIR::ExternBlock&)` dispatches each external item into this visitor.
- Intrinsic extern items integrate with `rust-compile-intrinsic.cc`; all other extern items become imported symbols for later call/reference lowering.

## Risks
- Generic extern functions are only compiled when a concrete instantiation is supplied.
- `extern type` is explicitly unsupported.
- `link_name` parsing is forgiving but currently lacks duplicate-attribute warnings beyond a comment.

## Test/Build Signals
- The implementation emits `rust_fatal_error`, `rust_error_at`, and `rust_sorry_at` for unresolved types, malformed attributes, and unsupported extern types.
- Imported symbol correctness will often only be validated at link time or when calls are lowered later.
