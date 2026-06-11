# Research: sources/bpftrace/src/btf/btf.cpp

Source group: `group-004692-cef65c9e07dc`
Grouped report: `Docs/researches/groups/group-004692-cef65c9e07dc_research.md`

## `sources/bpftrace/src/btf/btf.cpp`
- Purpose: implements a standalone BTF type-system abstraction over libbpf, including parsing serialized BTF, constructing new types, inspecting fields, relocating/appending/distilling type graphs, and pretty-printing.
- Important symbols/configuration: `detail::Handle` lifetime wrapper; error types `ParseError`, `TypeError`, `UnknownType`, `KindMismatch`; `BaseType::size/alignment`; type builders like `Integer::add`, `Struct::add`, `Union::add`, `FunctionProto::add`; `Types::parse/distill/relocate/append/emit_decl`.
- Dependencies/integration: relies on libbpf BTF builders/introspection, `util::TempFile` for parse-from-bytes, and `helpers::getMapInfo()` for custom `Struct` formatting. It is a generic type library reused by compat/IR-building helpers.
- Risks: parse path writes bytes to temp files rather than parsing from memory directly; some builder calls ignore individual libbpf return codes inside loops; unions are size-only in some conversions; unsupported types often degrade to error or weak placeholder handling.
- Study notes: `Handle` keeps split-BTF base objects alive via `base_`; `Struct::add` computes layout from alignment/size, but cannot encode bitfields; pretty-printing treats specially shaped anonymous structs as encoded map descriptors.
