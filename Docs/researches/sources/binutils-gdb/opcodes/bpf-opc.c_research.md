# Research: sources/binutils-gdb/opcodes/bpf-opc.c

Source group: `group-000538-052df0a6de6c`
Grouped report: `Docs/researches/groups/group-000538-052df0a6de6c_research.md`

## `sources/binutils-gdb/opcodes/bpf-opc.c`
- Purpose: central BPF opcode table plus encoding/decoding helpers used by both assembler-side matching and disassembler-side field extraction.
- Important symbols: `bpf_opcodes[]` is the canonical ordered opcode database with normal/pseudoc templates, minimum ISA version, mask, and opcode bits; `bpf_handle_endianness` rewrites field layout for little-endian BPF; `bpf_match_insn` scans the table; `bpf_extract_*` helpers decode src/dst/offset/immediates; `bpf_get_opcode` provides indexed access.
- Configuration/data model: instruction identity is mask-and-value based, with per-entry ISA version gating; comments explicitly require the table to stay sorted because matching/parsing depend on sequential order.
- Dependencies: depends on `opcode/bpf.h` for `struct bpf_opcode`, instruction IDs, mask constants, and instruction field meanings.
- Integration role: this is the shared ABI-like description layer for BPF instruction formats; `bpf-dis.c` depends on it for both recognition and operand extraction.
- Risks: `bpf_match_insn` is linear search, so precedence and alias behavior are entirely table-order dependent; static globals are absent here, but correctness depends on the table staying sorted and on `version` being initialized sensibly by callers.
- Study notes: little-endian handling is not byte-swapping the full 64-bit word uniformly; it reorders BPF’s field groups (`code`, `dst/src`, `offset16`, `imm32`) to normalize later bit extraction.
