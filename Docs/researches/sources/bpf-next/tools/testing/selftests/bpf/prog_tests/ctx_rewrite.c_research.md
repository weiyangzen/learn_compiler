# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ctx_rewrite.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ctx_rewrite.c`
- Purpose: meta-test for verifier context-access rewriting. It generates tiny BPF programs with `LDX`, `STX`, or `ST` against specific context offsets, disassembles the translated program, and pattern-matches it against architecture-aware expectations in `test_cases[]`.
- Dependencies/integration: uses vmlinux BTF for symbolic field offsets, regex-based pattern parsing, `get_xlated_program()`, and `disasm_insn()`. Risks/study notes: this is one of the more intricate userspace harnesses; understanding `match_pattern()` and field-offset resolution is key, and failures are debugged with side-by-side disassembly/pattern output.
