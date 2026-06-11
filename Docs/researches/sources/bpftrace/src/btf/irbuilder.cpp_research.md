# Research: sources/bpftrace/src/btf/irbuilder.cpp

Source group: `group-004692-cef65c9e07dc`
Grouped report: `Docs/researches/groups/group-004692-cef65c9e07dc_research.md`

## `sources/bpftrace/src/btf/irbuilder.cpp`
- Purpose: converts standalone BTF types into LLVM IR types.
- Important symbols/configuration: `intType()`, overloads `getType(...)` for integers, pointers, arrays, structs, unions, enums, typedef/qualifiers, and function prototypes.
- Dependencies/integration: bridges the `bpftrace::btf` library to LLVM IR construction, likely for codegen or tests around synthetic BTF-based type reconstruction.
- Risks: unions are lowered to packed single-field byte arrays; pointer address spaces are ignored and become generic `ptr`; struct packing is inferred from monotonically increasing bit offsets and may not faithfully represent all layouts/bitfields.
- Study notes: variadic functions are detected by a trailing `void` parameter in `FunctionProto`.
