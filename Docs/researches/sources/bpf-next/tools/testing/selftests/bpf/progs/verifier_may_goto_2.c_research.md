# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_may_goto_2.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_may_goto_2.c`
C-language counterpart to the raw `may_goto` tests, relying on `bpf_experimental.h` loop macros such as `can_loop`. Important symbols are global `gvar` and three loops over `tmp[3]`, which collectively exercise compiler-generated `may_goto` lowering in ordinary C control flow. Integration role is end-to-end coverage from C source through LLVM/BPF lowering into verifier-accepted code.
