# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tracing_struct.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tracing_struct.c`
- Purpose: validates tracing ABI handling for struct and union arguments, including many-argument cases and register decomposition.
- Important symbols: `test_struct_args()`, `test_struct_many_args()`, `test_union_args()`, and a large set of BSS capture slots like `t1_a_a`, `t7_f_b`, `ut2_b_a`.
- Dependencies: `tracing_struct.skel.h`, `tracing_struct_many_args.skel.h`, `trigger_module_test_read()`.
- Integration role: exercises how traced kernel/module functions pass structured arguments into BPF-visible contexts.
- Risks: tightly coupled to the corresponding BPF programs and the test module ABI; if either changes, many fixed-value assertions break.
- Study notes: each numbered `tN_*` group corresponds to a distinct target prototype/layout scenario.
