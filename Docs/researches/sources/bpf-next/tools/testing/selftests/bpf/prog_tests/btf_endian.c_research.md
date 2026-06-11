# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_endian.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_endian.c`
Purpose: verifies BTF raw serialization/deserialization across endianness changes, including reopening swapped raw data and appending new types after endian flips.

Important symbols/configuration: `test_btf_endian()` derives host endianness at compile time, flips via `btf__set_endianness()`, compares raw blobs from `btf__raw_data()`, checks swapped `btf_header.magic`, then adds a `VAR` and ensures reparsed swapped BTF exposes native logical fields.

Dependencies/integration: depends on libbpf BTF raw APIs and selftests assertions. Uses `btf_dump_test_case_syntax.bpf.o` as fixture input.

Risks: assumes endianness toggling is lossless and that raw-data identity across reparsing holds exactly. Coverage is focused on header/type decoding, not broader semantic equivalence for all kinds.

Study notes: the last phase matters most: it shows that non-native raw storage must still decode to sane in-memory `struct btf_type` accessors after mutation.
