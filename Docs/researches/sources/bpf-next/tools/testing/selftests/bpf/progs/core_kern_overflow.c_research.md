# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/core_kern_overflow.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/core_kern_overflow.c`
Purpose: focused CO-RE type-existence overflow/depth test using nested function-pointer typedefs. The only state is `proto_out`, set by `core_relo_proto()` via `bpf_core_type_exists(func_proto_typedef_nested2)`; it integrates as a minimal overflow edge case and is brittle only to BTF/type-resolution limits.
