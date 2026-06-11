# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/core_reloc_types.h

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/core_reloc_types.h`
Purpose: schema/header fixture defining many source and target-side type variants for CO-RE relocation tests. Important content is the large family of `core_reloc_*` structs/enums/typedefs covering nesting, arrays, primitives, modifiers, bitfields, size/type existence, type IDs, and enum value relocation; integration is purely as shared BTF/type-layout input for tests, and study should focus on naming conventions like `___diff`, `___err_*`, and paired “compatible vs incompatible” layouts rather than runtime behavior.
