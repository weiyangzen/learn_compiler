# Research: sources/bpf-next/arch/x86/tools/insn_decoder_test.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/tools/insn_decoder_test.c`
Purpose: validates `insn_decode()` length decoding against objdump output. Important symbols: `parse_args()`, `dump_insn()`, `main()`, `x86_64` mode selection. Dependencies: reformatted objdump stream, inlined `inat.c`/`insn.c`, `linux/kallsyms.h` for buffer sizing. Integration role: regression test for decoder correctness against real binaries. Risks/study notes: only checks decoded length vs disassembly byte count; malformed input exits hard.
