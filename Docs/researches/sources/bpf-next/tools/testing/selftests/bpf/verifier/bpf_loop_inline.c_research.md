# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/bpf_loop_inline.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/bpf_loop_inline.c`
- Purpose: tests verifier/JIT inlining of `bpf_loop()` callbacks into pseudo-calls, including BTF-described subprograms and stack-slot placement.
- Important symbols/config: `BTF_TYPES` defines minimal raw BTF for `main` and callback functions; `PSEUDO_CALL_INSN()` and `HELPER_CALL_INSN()` describe expected rewritten instructions. Cases cover when loop calls should inline, should remain helper calls, dead callback functions, stack-slot layout for loop variables, and a big-program filler path.
- Dependencies/integration: heavily coupled to the verifier/JIT rewrite pipeline and harness features like `.expected_insns`, `.unexpected_insns`, `.func_info`, and `.fill_helper`.
- Risks: these are brittle structural tests, sensitive to instruction rewriting details, func-info indices, and stack-layout policy. Comments reveal why direct macros like `BPF_CALL_REL` are avoided here.
- Study notes: this is one of the richer files for understanding how selftests assert not just accept/reject, but exact rewritten instruction shapes.
