# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/kfunc_implicit_args.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kfunc_implicit_args.c`
Purpose: tests implicit `bpf_prog_aux` argument handling for kfuncs. It demonstrates successful calls to normal and legacy forms, explicit failure for illegally exported `_impl` symbol resolution, and a legacy `_impl` symbol that remains callable. Risk focus is symbol exposure and loader-side resolution, not runtime branching.
