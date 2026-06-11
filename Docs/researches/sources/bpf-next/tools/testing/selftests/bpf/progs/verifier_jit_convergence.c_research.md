# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_jit_convergence.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_jit_convergence.c`
Single x86_64 JIT convergence test that builds a complex branch/jump graph around random control flow, map lookup, and value updates. `map_hash`, `value_t`, the large inline-assembly CFG, and `__jited("pushq %rbp")` are the important anchors, showing this is about stable JIT codegen through merged conditional and unconditional jump paths rather than helper semantics alone. Risk is backend divergence: verifier acceptance may stay correct while JIT block layout or patching regresses.
