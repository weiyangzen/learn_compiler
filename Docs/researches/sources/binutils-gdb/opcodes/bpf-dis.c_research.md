# Research: sources/binutils-gdb/opcodes/bpf-dis.c

Source group: `group-000538-052df0a6de6c`
Grouped report: `Docs/researches/groups/group-000538-052df0a6de6c_research.md`

## `sources/binutils-gdb/opcodes/bpf-dis.c`
- Purpose: BPF disassembler frontend supporting two presentation dialects, classic mnemonic syntax and pseudo-C syntax.
- Important symbols: global settings `asm_dialect`, `asm_bpf_version`, and `asm_obase`; `print_bpf_disassembler_options` exposes `-M` options; `parse_bpf_dis_option(s)` updates globals; `print_register` adapts register spelling by template tag; `print_insn_bpf` reads 8 or 16 bytes, chooses ISA version, matches opcode, and expands template tags.
- Configuration model: ISA version can come from `-M v1/v2/v3/v4/xbpf` or from ELF `e_flags & EF_BPF_CPUVER`; number base is configurable via `hex/oct/dec`; syntax comes from opcode templates selected by `asm_dialect`.
- Dependencies: uses `opcode/bpf.h` helpers like `bpf_match_insn` and field extractors, ELF header access via `elf_elfheader`, BFD endianness and memory hooks, and styled output callbacks from `disassemble_info`.
- Integration role: bridges generic disassembler I/O with the BPF opcode table by expanding `%` tags such as destination/source registers, 16-bit offsets, 32-bit immediates, and split 64-bit immediates.
- Risks: disassembler settings are file-static and persist across calls/targets; options are reparsed by mutating `info->disassembler_options = NULL`; ELF-version auto-detection leaves `asm_bpf_version` sticky once set, which can surprise multi-file reuse.
- Study notes: template-driven emission is compact but tightly coupled to tag conventions in `bpf_opcodes[]`; `%i64` handling is the only path that extends instruction size from 8 to 16 bytes.
