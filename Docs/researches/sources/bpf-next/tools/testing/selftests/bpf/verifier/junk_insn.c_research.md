# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/junk_insn.c

Source group: `group-004606-337fe5ce5f47`
Grouped report: `Docs/researches/groups/group-004606-337fe5ce5f47_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/junk_insn.c`
Purpose: negative tests for malformed or reserved-field instructions. Important symbols are raw opcodes via `BPF_RAW_INSN(...)` and exact expected diagnostics like `unknown opcode` or `uses reserved fields`. Integration role: protects verifier front-end decoding and ABI validation. Risks/study notes: these are opcode-format tests, so outcomes depend on instruction encoding rules rather than helper/prog-type context.
