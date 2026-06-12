# Research: sources/bison/src/derivation.h

- Purpose: Declares the derivation-tree abstraction used to print counterexample examples and derivation traces.
- Important APIs/data structures: Opaque `struct derivation`, `derivation_list`, inline list helpers, constructors `derivation_new` and `derivation_new_leaf`, lifecycle APIs `derivation_free` and `derivation_retain`, renderers `derivation_print` and `derivation_print_leaves`, size query `derivation_size`, and sentinel accessor `derivation_dot`.
- Control flow: Callers build trees bottom-up, optionally retain shared nodes, print either full trees or leaf strings, and free reference-counted structures when done.
- Dependencies: `gl_linked_list.h`, `gl_xlist.h`, and `gram.h`.
- Integration points: Used almost exclusively by the counterexample subsystem but also depends on glyph rendering support in the implementation.
- Risks: Ownership is explicit and reference-count-based rather than purely tree-owned, so callers must retain/free consistently when sharing subtrees.
- Test/build signals: The separate leaf-only and tree-printing entry points provide clear observable output modes for verifying derivation formatting.
