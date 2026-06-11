# Research: sources/elfutils/tests/run-eu-search-macros.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-eu-search-macros.sh`
- Purpose/integration: thread-safety regression for parallelized macro parsing. It reuses the same interesting corpora as `run-dwarf-getmacros.sh`, including invalid-opcode data, but only checks helper success.
- Risks/study notes: like the other `eu-search-*` tests, this is race/crash oriented rather than semantic. Fixed offsets (`0xb`, `0x84`) show it is still probing meaningful parser states.
