# Research: sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-base.h

## Purpose
This header exposes the public registry of AArch64 SVE builtin base implementations for the local target subsystem. Its role is to declare one `extern const function_base *const` symbol per builtin family so that other compilation units can reference canonical implementation objects without knowing their concrete classes.

## Important APIs/data structures
- The primary data structure is the namespace-scoped symbol set under `aarch64_sve::functions`, where each entry has type `const function_base *const`.
- A second registry namespace, `aarch64_sve::neon_sve_bridge_functions`, exposes bridge builtins such as `svset_neonq`, `svget_neonq`, and `svdup_neonq`.
- The header is effectively a symbol table: names such as `svadd`, `svld1`, `svwhilelt`, `svrecpe`, `svst1_scatter`, `svmmla`, and many others are declared here but defined elsewhere.
- The declarations rely on the `function_base` abstraction, making callers depend on virtual behavior rather than concrete implementation classes.

## Control flow
- There is no runtime logic in this file.
- Compile-time flow is straightforward:
  - include guard `GCC_AARCH64_SVE_BUILTINS_BASE_H` prevents duplicate inclusion,
  - declarations are placed into `namespace aarch64_sve`,
  - consumers include the header to gain access to the builtin base registry,
  - definitions are later provided by [`aarch64-sve-builtins-base.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-base.cc).

## Dependencies
- Assumes `function_base` is already declared before inclusion or through transitive include order from the surrounding builtin framework.
- Depends semantically on `aarch64-sve-builtins-base.cc`, which provides the actual object definitions behind every `extern` declaration.
- Depends conceptually on the builtin inventory in [`aarch64-sve-builtins-base.def`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-base.def), since the declared names are meant to match builtin families recognized by the generator.
- The namespace structure also matches conventions used by the rest of the SVE builtin subsystem.

## Integration points
- Downstream code can import this header to resolve a builtin family name to its canonical `function_base` implementation object.
- The header is the declaration counterpart to the `FUNCTION(...)` and `NEON_SVE_BRIDGE_FUNCTION(...)` definitions emitted in `base.cc`.
- The broad symbol coverage shows it serves as a central rendezvous point across multiple feature subsets, including base SVE, non-streaming SVE, BF16, I8MM, F32MM/F64MM, and NEON/SVE bridge support.
- Any code that constructs builtin descriptors or dispatch tables can use these declarations without coupling to concrete implementation class names.

## Risks
- The file is manually enumerated and large. Declaration/definition skew is a maintenance risk: missing declarations, stale declarations, or spelling mismatches will surface only at compile or link time.
- Because all entries share the same pointer type, type-level checking is minimal. An incorrect symbol can still compile if it resolves to some other `function_base` object.
- The list spans multiple feature domains; if the underlying `.def` inventory evolves without synchronized updates here, consumers may observe missing or obsolete builtin symbols.

## Test/build signals
- Successful compilation requires `function_base` to be visible and every declared symbol to have exactly one definition elsewhere.
- Link-time success against `aarch64-sve-builtins-base.cc` is the key structural signal.
- A practical validation signal is that generated builtin tables and target-specific intrinsic handlers can reference all expected registry names without unresolved externals.
- The header contains no direct tests; failures are likely to appear as compile errors, duplicate definition issues, or unresolved symbol errors during GCC target builds.
