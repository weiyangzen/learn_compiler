# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_ksyms_module.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_ksyms_module.c`
Module-symbol and module-kfunc selftest for `bpf_testmod`. Important symbols are percpu `bpf_testmod_ksym_percpu`, strong and weak module kfuncs, the repeated `REPEAT_256` macro stress case, and output `out_bpf_testmod_ksym`. It validates module kfunc relocation, weak unresolved behavior, and BTF FD reuse under many calls.
