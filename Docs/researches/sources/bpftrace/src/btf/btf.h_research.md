# Research: sources/bpftrace/src/btf/btf.h

Source group: `group-004692-cef65c9e07dc`
Grouped report: `Docs/researches/groups/group-004692-cef65c9e07dc_research.md`

## `sources/bpftrace/src/btf/btf.h`
- Purpose: declares the standalone BTF type model and variant-based API for representing and manipulating BTF kinds.
- Important symbols/configuration: `detail::Handle`; error classes; `BaseType`; `Type<T,Kind>` CRTP; concrete wrappers (`Integer`, `Pointer`, `Struct`, `Function`, `Var`, etc.); `VariantType`; `FieldInfo`; `Types` container/iterator.
- Dependencies/integration: this API isolates libbpf `struct btf*` details behind typed wrappers and result-based lookup/build methods; higher-level helpers convert these into bpftrace-native `SizedType` or LLVM IR.
- Risks: `VariantType::lookup(handle, type_id)` asserts the BTF entry exists; forward declarations and float support are intentionally limited.
- Study notes: `ValueType` excludes non-value BTF entities; `AnyType` includes all kinds. `Types` can be constructed empty, cloned as split BTF, or based on an existing raw `struct btf *`.
