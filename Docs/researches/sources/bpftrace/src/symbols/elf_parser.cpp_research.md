# Research: sources/bpftrace/src/symbols/elf_parser.cpp

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/symbols/elf_parser.cpp`
Purpose: ELF/USDT parsing implementation. Important symbols: `ELFParseError`, `PairHash`, `ELFParser::parse_segments`, `ELFParser::find_section_by_name`, `parse_usdt_probe_entry`, `make_usdt_probe_enumerator`, and `USDTProbeEnumerator::enumerate_probes`. Dependencies: libelf/gelf, filesystem, POSIX file APIs, `util::hash_combine`, and types from `elf_parser.h`. Integration role: shared backend for extracting PT_LOAD segments and `.note.stapsdt` entries from user binaries, later used by user-space symbol/USDT discovery. Risks/study notes: note parsing is defensive but only retains provider/name/semaphore address, not argument metadata; deduping is by `(provider,name)` pair, so multiple probes with same logical identity collapse; error text uses `strerror(-errno)` in places where libelf may set errors differently.
