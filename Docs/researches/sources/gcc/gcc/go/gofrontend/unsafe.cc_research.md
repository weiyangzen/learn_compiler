# Research: sources/gcc/gcc/go/gofrontend/unsafe.cc

## Purpose
`unsafe.cc` installs the builtin Go `unsafe` package into the frontend’s import/binding system. It creates or reuses `unsafe.Pointer` and declares the compiler-known builtin functions such as `Sizeof`, `Offsetof`, `Alignof`, `Add`, and `Slice`.

## Important APIs/data structures
- `Gogo::import_unsafe` is the package-level entry point used when source imports `unsafe`.
- `Gogo::add_unsafe_bindings` populates the package `Bindings` object.
- `Package`, `Bindings`, and `Named_object` are the core integration data structures for imported package state.
- `Type::make_pointer_type`, `make_void_type`, `lookup_integer_type`, and `make_function_type` build the unsafe types and builtin signatures.
- `Named_type::clear_is_visible`/`set_is_visible` are used to manage visibility of `unsafe.Pointer` during import sequencing.

## Control flow
- `import_unsafe` calls `add_imported_package("unsafe", ...)` and exits early on package-creation failure.
- On success it records the package in `imports_`, delegates binding population to `add_unsafe_bindings`, marks `unsafe.Pointer` visible, and optionally dot-imports all package declarations into globals when `add_to_globals` is true.
- `add_unsafe_bindings` is idempotent: it returns immediately if `Sizeof` already exists.
- It creates or validates `Pointer` as `*void`, temporarily clears visibility, looks up `uintptr`, and then builds the builtin function declarations with the right builtin/varargs flags.
- The trailing `imported_unsafe_` gate ensures `go_imported_unsafe()` is only signaled once.

## Dependencies
- Includes `go-c.h`, `types.h`, and `gogo.h`.
- Uses `Linemap::predeclared_location()` and `unknown_location()` to stamp builtin declarations.
- Relies on the frontend package/import system and builtin type registry already being initialized.

## Integration points
- Parser/import handling routes `unsafe` imports here instead of treating the package like a normal parsed package.
- Later semantic and lowering passes recognize these declarations because the function types are flagged builtin or varargs as appropriate.
- Write-barrier and expression-lowering code elsewhere depend on `unsafe.Pointer` existing as pointer-to-void, matching `Type::is_unsafe_pointer_type()`.

## Risks
- The implementation is comment-marked as table-worthy but hard-coded. Any language/runtime expansion of `unsafe` requires editing this logic directly.
- The representation of `unsafe.Pointer` as `*void` is an important convention used elsewhere; changing it would ripple through type predicates and lowering code.
- Visibility management is easy to get wrong during imports: the type may exist before it is meant to be exported from the current import context.

## Test/build signals
- Successful parsing/type-checking of code importing `unsafe` is the immediate signal.
- Builtin signatures here must match later frontend expectations for compile-time handling of `Sizeof`, `Offsetof`, `Alignof`, `Add`, and `Slice`; mismatches surface as semantic errors or incorrect lowering.
- The one-time `go_imported_unsafe()` notification is a build/runtime integration signal for libgo/frontend coordination.
