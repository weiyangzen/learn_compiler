# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/jmp32.c

Source group: `group-004606-337fe5ce5f47`
Grouped report: `Docs/researches/groups/group-004606-337fe5ce5f47_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/jmp32.c`
Purpose: a dense selftest table for 32-bit jump verifier semantics across `JSET/JEQ/JNE/JGE/JGT/JLE/JLT/JSGE/JSGT/JSLE/JSLT`, including immediate-vs-register forms, signed-vs-unsigned behavior, upper-32-bit masking, and range-deduction cases. Important symbols are the `BPF_JMP32_*` macros, randomized scalar setup helpers like `BPF_RAND_UEXT_R7`/`BPF_RAND_SEXT_R7`, map/helper fixups, and `.retvals` fixtures proving runtime behavior. Integration role: this feeds the generic verifier harness, so most value is in expected accept/reject and verifier-state refinement, not in standalone program logic. Risks/study notes: many cases rely on subtle “upper bits ignored for 32-bit ops” and on verifier-inserted nospec comments; when reading, separate execution semantics from verifier proof obligations.
