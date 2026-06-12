# Research: sources/gcc/gcc/jit/jit-target.h

## Purpose
This header defines the data structures and function declarations for target-specific JIT behavior. It gives the JIT frontend a small, queryable container for target metadata and declares the generated target hook vector.

## Important APIs/data structures
- Macro adapters `DEFHOOKPOD`, `DEFHOOK`, `HOOKSTRUCT` used to turn `jit-target.def` into a concrete hook-struct declaration.
- `hash_cstr`, `CStringHash`, `CStringEqual`: helper hash/equality utilities for storing raw C strings in unordered containers by value semantics.
- `struct target_info`:
  - `m_info`: `unordered_map<const char *, unordered_set<const char *>>` of target-info key/value pairs.
  - `m_arch`: selected architecture string.
  - `m_supported_target_dependent_types`: set of `gcc_jit_types`.
  - `has_target_value(...)`: lookup helper.
- External interface: `targetjitm`, `jit_target_init`, `jit_target_set_arch`, `jit_target_add_supported_target_dependent_type`, `jit_add_target_info`, `jit_get_target_info`.

## Control flow
Runtime behavior is limited to queries and helper declarations; `has_target_value` is implemented out-of-line in `jit-target.cc`. Most of the file’s effect is compile-time generation of the target hook struct.

## Dependencies
- Public JIT enums from `libgccjit.h`.
- C++ containers `unordered_map` and `unordered_set`.
- C-string hashing relies on `std::_Hash_bytes`, `strlen`, and `strcmp`.
- Pulls in `jit-target.def` for hook vector shape.

## Integration points
- Used by both recording and playback code to carry target metadata across the compile pipeline.
- The declared `targetjitm` instance is the target-specific customization entrypoint invoked from `jit-target.cc`.
- `target_info` is moved out of playback contexts and returned to higher-level consumers.

## Risks
- `std::_Hash_bytes` is a library-internal implementation detail; using it can reduce portability across standard library implementations.
- Raw `const char *` keys/values mean lifetime stability is essential; hash/equality avoid pointer-identity bugs but not dangling pointers.
- The file mixes macro-generated ABI with C++ containers, so changes require care around both compiler and runtime behavior.

## Test/build signals
- Presence of dedicated hash/equality helpers suggests prior attention to correctness of target-info lookups.
- Cross-target builds are the primary validation signal because the hook struct must match target overrides exactly.
