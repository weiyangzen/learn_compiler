# Research: sources/bpf-next/tools/testing/selftests/bpf/disasm_helpers.h

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/disasm_helpers.h`
- Purpose: declaration header for `disasm_insn()`.
- Important symbols: `struct bpf_insn *disasm_insn(struct bpf_insn *insn, char *buf, size_t buf_sz);`
- Dependencies/integration: paired with `disasm_helpers.c`.
- Risks/study notes: minimal API; caller manages iteration state and output buffer lifetime.
