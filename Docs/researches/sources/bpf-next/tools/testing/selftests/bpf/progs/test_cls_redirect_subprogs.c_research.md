# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_cls_redirect_subprogs.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_cls_redirect_subprogs.c`
One-line build variant that defines `SUBPROGS` and includes `test_cls_redirect.c`. Its role is to recompile the same classifier with subprogram-friendly inlining choices (`INLINING __noinline`) to stress different verifier/codegen behavior.
