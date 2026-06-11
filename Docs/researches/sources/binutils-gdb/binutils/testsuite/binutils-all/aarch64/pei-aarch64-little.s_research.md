# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/aarch64/pei-aarch64-little.s

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/aarch64/pei-aarch64-little.s`
Purpose: PE/COFF-flavored AArch64 assembly with DWARF CFI directives. It models two simple functions, `foo` and `main`, with stack adjustments and unwind metadata.

Important symbols/configuration: `.cfi_startproc`, CFA offset/register changes, `stp/ldp` frame setup, `.ident`, and `.note.GNU-stack`. It depends on assembler support for AArch64 CFI and PEI target emission.

Integration role: validates object generation and disassembly/unwind dumping for little-endian PEI AArch64 targets. The file is suitable for tests around symbol sizing, prologue decoding, and frame info extraction.

Risks/study notes: emitted unwind/CFI metadata is the key artifact; instruction bodies are conventional and low risk.
