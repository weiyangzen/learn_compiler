# Research: sources/gcc/libcpp/include/mkdeps.h

## Purpose
`mkdeps.h` declares libcpp's dependency-generation interface for Makefile-style outputs and the P1689R5 structured module-dependency format.

## Important APIs/Data Structures
- `mkdeps` is an opaque class; clients are expected to manipulate it only through the exported functions.
- Lifecycle functions: `deps_init` and `deps_free`.
- Target/dependency mutation functions: `deps_add_vpath`, `deps_add_target`, `deps_add_default_target`, `deps_add_module_target`, `deps_add_module_dep`, `fdeps_add_target`, and `deps_add_dep`.
- Output/persistence functions: `deps_write`, `deps_write_p1689r5`, `deps_save`, and `deps_restore`.

## Control Flow
- A client creates a dependency buffer with `deps_init`.
- During preprocessing, the client or libcpp implementation accumulates targets and dependency edges in insertion order, optionally adding vpath stripping rules and module-specific metadata.
- At the end of preprocessing, the dependency state is emitted either as classic make dependencies or as structured P1689R5 output.
- `deps_save` / `deps_restore` support serialization, which aligns with precompiled-header workflows where dependency state may be preserved and replayed.

## Dependencies
- Includes `cpplib.h`, so dependency output can refer back to `cpp_reader` configuration and diagnostics state when writing.
- The interface uses `FILE *`, booleans, and libcpp types, but hides all concrete storage details inside the opaque `mkdeps` implementation.

## Integration Points
- `files.cc` integrates directly with this API through `deps_add_dep` when files are first included or embedded.
- `cpplib.h` exposes `cpp_get_deps`, making dependency accumulation part of the standard reader workflow.
- Module support hooks (`deps_add_module_target`, `deps_add_module_dep`, `deps_write_p1689r5`) make this interface relevant beyond classic C/C++ header dependency generation.

## Risks
- The implementation is opaque, so correctness depends on call ordering and option consistency rather than on type-level guarantees.
- Dependency semantics vary by mode: missing-file behavior, phony targets, main-file suppression, and module output all depend on `cpp_options::deps`.
- Serialized dependency state introduces compatibility pressure if the hidden representation changes.

## Test/Build Signals
- The presence of both text and structured output APIs suggests multiple downstream consumers and therefore broad regression sensitivity.
- This header contains declarations only; build validation comes from successful linkage against the `mkdeps` implementation and correct outputs from preprocessing modes that enable dependencies.
