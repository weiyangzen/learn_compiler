# Research: sources/bcc/tests/python/test_disassembler.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_disassembler.py`
- Purpose: validates BCC’s instruction disassembler and map layout decoder.
- Important symbols/configuration: `BPFInstr` mirrors raw eBPF instruction layout; `TestDisassembler.opcodes` maps opcode bytes to expected disassembly formats; `format_instr()` normalizes immediates/offsets.
- Dependencies: `bcc.BPF`, `bcc.disassembler`, `ctypes`, `random`.
- Integration role: covers two layers: whole-function disassembly via `BPF.disassemble_func()` and raw instruction decoding via `disassembler.disassemble_str()`. Also validates `decode_table()` struct pretty-printing.
- Risks: opcode table is explicit and brittle; any disassembler format change will break many assertions even if semantics stay correct.
- Study notes: useful reference for expected textual ISA rendering and for BCC’s Python-side map introspection output shape.
