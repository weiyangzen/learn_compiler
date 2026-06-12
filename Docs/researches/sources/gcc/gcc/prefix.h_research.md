# Research: sources/gcc/gcc/prefix.h

## Purpose
`prefix.h` is the small C-compatible public interface for path-prefix translation implemented by `prefix.cc`. It exists primarily so non-C++ clients, explicitly the Ada frontend, can call the relocation helpers with C linkage.

## Important APIs/Data Structures
- `char *update_path(const char *path, const char *key)`: translates a path relative to the configured or overridden prefix and returns newly allocated storage.
- `void set_std_prefix(const char *, int)`: overrides the standard prefix used by `update_path`.
- No custom structs or enums are defined; the header is intentionally minimal.

## Control Flow
- Compile-time only: the header wraps declarations in `extern "C"` when included from C++.
- Runtime flow is delegated entirely to `prefix.cc`; the header’s role is to standardize the callable surface and ownership contract.

## Dependencies
- No internal GCC headers are included beyond the guard logic; it is intentionally lightweight.
- Depends on the implementation in `prefix.cc` to satisfy the declared symbols.

## Integration Points
- Declares the API consumed by the Ada frontend with C convention.
- Encodes the ownership rule in comments: `update_path` always returns malloc-managed memory that the caller must free.
- Serves as the stable boundary for any client that needs relocatable path handling without pulling in GCC internal C++ types.

## Risks
- The simplicity of the header means most correctness risk is contractual: callers must free returned memory and must pass valid prefix lengths to `set_std_prefix`.
- Any signature drift from `prefix.cc` would become an ABI/API break for C callers.

## Test/Build Signals
- Include guards and `extern "C"` wrapping are the main compile-time safety signals.
- The comment documenting Ada usage is the key integration signal that this header participates in cross-language linking, so build coverage needs to include that linkage path.
- No local tests or inline assertions exist here.
