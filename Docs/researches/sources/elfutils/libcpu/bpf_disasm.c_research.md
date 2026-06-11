# Research: sources/elfutils/libcpu/bpf_disasm.c

Source group: `group-004708-830f1d6bb1f6`
Grouped report: `Docs/researches/groups/group-004708-830f1d6bb1f6_research.md`

## `sources/elfutils/libcpu/bpf_disasm.c`
Purpose: eBPF instruction decoder/pretty-printer implementing the backend disassembler callback signature. Important symbols: `bpf_disasm`, `bswap_bpf_insn`, large opcode switch, formatting macros (`REG`, `LOAD`, `STORE`, `J64`, etc.). Dependencies: `bpf.h`, `common.h`, `libeblP.h`, `gelf.h`; uses `MY_ELFDATA` vs backend `ebl->data` for endianness. Integration role: one CPU backend plugged into libasm/libebl disassembly flow. Risks/study notes: symbol callback is unused; invalid or truncated double-word immediate instructions back up `*startp` carefully, so partial-buffer behavior matters for callers.
