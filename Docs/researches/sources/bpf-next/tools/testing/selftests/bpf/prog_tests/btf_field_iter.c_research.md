# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_field_iter.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_field_iter.c`
Purpose: tests internal BTF field iteration helpers over every supported kind shape represented here: names/strings and referenced type IDs.

Important symbols/configuration: global `fields[]` is the oracle, indexed by BTF type ID. `btf_field_iter_init(..., BTF_FIELD_ITER_STRS/IDS)` and `btf_field_iter_next()` are exercised for ints, pointers, arrays, structs/unions, enums, typedef/qualifiers, funcs, vars, tags, enum64, and datasec.

Dependencies/integration: uses libbpf public BTF builders plus internal iterator API from `bpf/libbpf_internal.h`. `VALIDATE_RAW_BTF` fixes the constructed layout before iteration assertions.

Risks: this test depends on internal iterator semantics and exact iteration order, so refactors in libbpf internals could break it without external ABI changes. `fields[]` is brittle because it is manually aligned with fabricated type IDs.

Study notes: useful for understanding what “fields” mean per kind: strings cover names/value names, IDs cover referenced type IDs or datasec var-info type IDs.
