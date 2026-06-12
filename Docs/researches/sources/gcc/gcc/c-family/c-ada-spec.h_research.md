# Research: sources/gcc/gcc/c-family/c-ada-spec.h

## Purpose
`c-ada-spec.h` is the narrow public interface for GCC's Ada-spec dumping feature. It defines the callback protocol used by C and C++ front ends to collect declarations and answer C++-specific semantic questions while `c-ada-spec.cc` performs rendering.

## Important APIs/data structures
- `enum cpp_operation` defines the semantic queries the implementation can ask of a C++-aware callback:
  - `HAS_DEPENDENT_TEMPLATE_ARGS`
  - `IS_ABSTRACT`
  - `IS_ASSIGNMENT_OPERATOR`
  - `IS_CONSTRUCTOR`
  - `IS_DESTRUCTOR`
  - `IS_COPY_CONSTRUCTOR`
  - `IS_MOVE_CONSTRUCTOR`
  - `IS_TEMPLATE`
  - `IS_TRIVIAL`
- Exported functions:
  - `collect_ada_nodes(tree, const char *)`
  - `collect_source_ref(const char *)`
  - `dump_ada_specs(void (*)(const char *), int (*)(tree, cpp_operation))`
- The header includes `pretty-print.h`, indicating the implementation is built around GCC's pretty-printer infrastructure even though the public surface keeps that detail mostly hidden.

## Control flow
- Front ends first register source files through `collect_source_ref()`.
- They then gather declarations for a given source file, eventually forwarding those declarations to `collect_ada_nodes()`.
- Finally they call `dump_ada_specs()`, passing:
  - a `collect_all_refs` callback that populates the declaration queue for each source file,
  - a `check` callback that answers `cpp_operation` queries, or `NULL` for plain C.
- The enum values show that the implementation does not hardcode C++ frontend logic; it asks targeted questions during rendering and changes output based on the answers.

## Dependencies
- Depends on GCC's `tree` type being visible to includers.
- Pulls in `pretty-print.h` from GCC infrastructure.
- Is tightly coupled to `c-ada-spec.cc`, which provides the only implementations of the declared functions and interprets `cpp_operation`.

## Integration points
- C frontend usage can pass `NULL` as the semantic-check callback and still use the same dumping pipeline.
- C++ frontend usage supplies a `check(tree, cpp_operation)` adapter so the shared dumper can identify templates, constructors, destructors, abstract members, trivial types, and dependent-template cases.
- The header is the contract boundary that lets the Ada-spec emitter stay in `c-family` code while still consulting frontend-specific semantics.

## Risks
- The callback interface is intentionally minimal, so adding new Ada-emission behaviors often requires extending `enum cpp_operation`, which is an ABI/API change for all includers.
- The semantic contract is implicit: callers must interpret each `cpp_operation` exactly as the implementation expects. A mismatched callback can produce syntactically valid but semantically wrong Ada bindings.
- The header exposes no ownership or lifecycle rules for queued source refs or collected nodes; those conventions are defined only by the implementation.

## Test/build signals
- Header-level regressions show up immediately as compiler build failures because the callback signatures and enum values are consumed directly by front ends.
- Functional validation depends on end-to-end `-fdump-ada-spec` tests in both C and C++ modes, especially for cases driven by `cpp_operation` decisions such as templates, constructors/destructors, abstract classes, and triviality-sensitive rendering.
