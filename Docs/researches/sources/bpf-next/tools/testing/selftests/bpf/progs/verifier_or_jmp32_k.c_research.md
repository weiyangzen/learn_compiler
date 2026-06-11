# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_or_jmp32_k.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_or_jmp32_k.c`
Single regression test around 32-bit OR/branch interactions on partially known scalars. The inline assembly performs ALU32 masking and several jump refinements, then tries to turn a wrong deduction into an invalid memory write. Integration role is branch/range precision coverage for `jmp32`; risk is incorrect narrowing of 32-bit subregister state.
