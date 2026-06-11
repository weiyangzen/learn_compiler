# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_write.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_write.c`
Purpose: exhaustive construction test for libbpf BTF-writing APIs, plus BTF concatenation and split-BTF merge behavior.

Important symbols/configuration: `gen_btf()` incrementally builds almost every relevant kind and asserts field-level structure with accessor helpers and `btf_type_raw_dump()`. `test_btf_add()` validates final serialized order. `test_btf_add_btf()` appends a second full BTF with `btf__add_btf()`. `test_btf_add_btf_split()` merges two splits on a common base, then dedups duplicate typedefs.

Dependencies/integration: pure libbpf builder API test with `btf_helpers.h`.

Risks: this is a dense executable spec of writer behavior; any change to forward-reference acceptance, raw dumping, enum/fwd encoding, or dedup merge semantics will trip many assertions.

Study notes: `gen_btf()` is the best single reference in this subset for how each `btf__add_*` API is expected to behave, including invalid-input handling.
