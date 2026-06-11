# Research: sources/bpf-next/tools/testing/selftests/bpf/jit_disasm_helpers.h

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/jit_disasm_helpers.h`
- Purpose: declaration header for JIT disassembly support.
- Important symbols: `get_jited_program_text(int fd, char *text, size_t text_sz)`.
- Dependencies/integration: paired with `jit_disasm_helpers.c`.
- Risks/study notes: API assumes caller already has a program FD and enough output space.
