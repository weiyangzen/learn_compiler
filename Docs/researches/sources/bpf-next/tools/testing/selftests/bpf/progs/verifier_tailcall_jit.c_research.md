# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_tailcall_jit.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_tailcall_jit.c`
- Purpose: x86-64 JIT test for tail-call counter plumbing across main/subprogram frames.
- Key symbols: `jmp_table` `PROG_ARRAY` seeded with `main`; auxiliary `sub()` issues raw helper call `call 12`; `__jited(...)` annotations assert emitted machine-code prologue/epilogue and counter handling.
- Dependencies/integration: architecture-specific (`__arch_x86_64`), relies on JIT text matching rather than verifier logs.
- Risks/study notes: fragile against harmless JIT codegen reshaping, stack-layout changes, or rethunk style changes; best read as a contract for how tail-call count pointer survives subprogram calls in JITed code.
