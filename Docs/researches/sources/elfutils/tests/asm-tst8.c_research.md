# Research: sources/elfutils/tests/asm-tst8.c

Source group: `group-004721-93a6a0a63e21`
Grouped report: `Docs/researches/groups/group-004721-93a6a0a63e21_research.md`

## `sources/elfutils/tests/asm-tst8.c`
- Purpose: verifies absolute-symbol emission, especially `STT_FILE` with `SHN_ABS`.
- Important symbols: `asm_newabssym(..., 0xfeedbeef, STT_FILE, STB_LOCAL)` and post-build symbol-table checks for section index, value, size, and type.
- Dependencies: `libasm`, `libelf`, i386 backend.
- Integration role: covers another specialized symbol form distinct from common and section-backed symbols.
- Risks: same single-symbol assumptions as `asm-tst7`; message text incorrectly says “expected common symbol” even though it is checking absolute symbols.
- Study notes: good place to confirm how libasm treats absolute/file symbols versus normal section symbols.
