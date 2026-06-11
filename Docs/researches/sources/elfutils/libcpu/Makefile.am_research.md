# Research: sources/elfutils/libcpu/Makefile.am

Source group: `group-004708-830f1d6bb1f6`
Grouped report: `Docs/researches/groups/group-004708-830f1d6bb1f6_research.md`

## `sources/elfutils/libcpu/Makefile.am`
Purpose: Automake recipe for CPU-specific disassembler support and the x86 table generator. Important configuration: builds `libcpu.a`/`libcpu_pic.a`, maintainer-mode generation of `*_dis.h`, custom `LEX`/`YACC` prefixes, `-fdollars-in-identifiers`, and `i386_gendis` tooling. Dependencies: `libeu.a`, libasm/libebl/libdw includes, generated defs/mnemonics files. Integration role: turns backend disassemblers and generated x86 decode tables into a reusable internal library. Risks/study notes: non-maintainer builds require pre-generated headers; the build uses GNU extensions in identifiers, which is intentional for operand formatter names.
