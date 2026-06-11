# Research: sources/bcc/tests/python/test_dump_func.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_dump_func.py`
- Purpose: smoke test for raw bytecode dumping of a compiled BPF function.
- Important symbols/configuration: `TestDumpFunc.test_return` compiles `int entry(void) { return 1; }` and compares `b.dump_func(b"entry")` against expected 16-byte instruction encoding.
- Dependencies: `bcc.BPF`.
- Integration role: verifies exact binary emission path, not just high-level loading/disassembly.
- Risks: tightly coupled to instruction encoding and optimizer output; even harmless codegen changes could alter expected bytes.
- Study notes: the expected blob corresponds to `r0 = 1; exit`.
