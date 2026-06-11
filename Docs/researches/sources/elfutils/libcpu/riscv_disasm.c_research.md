# Research: sources/elfutils/libcpu/riscv_disasm.c

Source group: `group-004709-a20ba873e667`
Grouped report: `Docs/researches/groups/group-004709-a20ba873e667_research.md`

## `sources/elfutils/libcpu/riscv_disasm.c`
- Purpose: implements `riscv_disasm`, a full instruction decoder/formatter for RISC-V variable-length instructions, including compressed 16-bit forms, standard 32-bit forms, and fallback hex rendering for longer/undefined encodings.
- Important symbols: `regnames`/`fregnames`; `known_csrs` plus `compare_csr`; formatting helpers `ADD_CHAR`/`ADD_STRING`/`ADD_NSTRING`; output callback contract via `DisasmOutputCB_t`.
- Dependencies: `libeblP.h` for `Ebl` and ELF class (`ELFCLASS32` vs 64-bit behavior), `memory-access.h` for endian-safe unaligned reads, libc formatting/string utilities.
- Integration role: architecture-specific backend for elfutils disassembly; builds mnemonic + operand arrays, then renders through a generic format-string mini-engine (`%m`, `%oN`, `%a`, etc.) before calling `outcb`.
- Risks: large hand-written decode tables are brittle; several `TODO translate address` cases mean branch/jump targets are printed numerically rather than symbolically; CSR name table is partial and tied to a 2019-era spec snapshot; invalid/reserved encodings sometimes become raw hex, sometimes pseudo-mnemonics.
- Study notes: the function is split first by instruction length, then by opcode-derived `idx`; many aliases/pseudoinstructions are normalized here (`nop`, `ret`, `mv`, `li`, `seqz`, `neg`, etc.), so semantic output is richer than raw opcode decoding.
