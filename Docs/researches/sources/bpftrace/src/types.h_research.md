# Research: sources/bpftrace/src/types.h

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/types.h`
Declares the type system surface: `Type`, `AddrSpace`, `StackMode`, `StackType`, `TimestampMode`, `SizedType`, factory functions, builtin-type lookup, type promotion helpers, and stream/string conversion. `SizedType` stores byte/bit width, pointee/element type, C/tuple/record structure links, signedness, sign-flexibility, address space, BTF pointer tags, context-access state, and array arity. Dependencies include `bpf/bpf.h` for `bpf_stack_build_id`, cereal serialization, config parsing, and LLVM-style `Result`. This header is the central contract shared across AST typing, map schema, BTF/C parser integration, and output code. Risks: many invariants are enforced only by `assert()`, `GetPointeeTy()` mutates propagated address-space semantics on return, and serialization omits some newer fields (`num_elements_`, `btf_type_tags_`, `sign_flexible_`, `ts_mode` are not archived here as shown), which is worth auditing if persisted state matters.
