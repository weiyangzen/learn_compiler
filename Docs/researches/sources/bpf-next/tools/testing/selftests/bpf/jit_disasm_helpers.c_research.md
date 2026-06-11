# Research: sources/bpf-next/tools/testing/selftests/bpf/jit_disasm_helpers.c

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/jit_disasm_helpers.c`
- Purpose: optional LLVM-backed helper to disassemble JITed native code for a loaded BPF program.
- Important symbols: `get_jited_program_text()`, `disasm_one_func()`, `lookup_symbol()`, local-label tracking structs, `HAVE_LLVM_SUPPORT` split, and use of `bpf_prog_get_info_by_fd()` to fetch JITed image and function lengths.
- Dependencies/integration: depends on LLVM C disassembler APIs when available, libbpf/test helpers, and `jit_disasm_helpers.h`.
- Risks/study notes: label handling is intentionally capped (`MAX_LOCAL_LABELS 32`). Without LLVM support it returns `-EOPNOTSUPP`. Output is rendered through `fmemopen()` into caller buffers.
