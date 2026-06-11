# Research: sources/bpftrace/src/symbols/elf_parser.h

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/symbols/elf_parser.h`
Purpose: public declarations for ELF/USDT parsing helpers. Important symbols: constants `USDT_NOTE_TYPE`, `USDT_NOTE_SEC`, `USDT_NOTE_NAME`; error type `ELFParseError`; PODs `elf_segment` and `usdt_probe_entry`; classes `ELFParser` and RAII `USDTProbeEnumerator`; factory `make_usdt_probe_enumerator`. Dependencies: libelf/gelf headers, `util/result.h`. Integration role: defines the parsing API consumed by `symbols/user.cpp` and potentially other symbol logic. Risks/study notes: `USDTProbeEnumerator` is move-only and owns raw `fd`/`Elf*`; correct cleanup depends on destructor and move constructor behavior.
