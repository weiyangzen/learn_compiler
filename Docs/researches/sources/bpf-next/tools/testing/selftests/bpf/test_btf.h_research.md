# Research: sources/bpf-next/tools/testing/selftests/bpf/test_btf.h

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_btf.h`
- **Purpose:** Macro toolkit for constructing raw BTF test data concisely.
- **Key symbols/config:** Encoding helpers for kinds, ints, arrays, structs, unions, vars, typedefs, qualifiers, func protos, tags, and sentinel `BTF_END_RAW`.
- **Dependencies/integration/risk notes:** ABI-relevant because it mirrors raw BTF record layouts/bit packing. Study value is in seeing exactly how selftests synthesize serialized BTF without handwritten word arrays.
