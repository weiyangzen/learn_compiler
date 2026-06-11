# Research: sources/elfutils/tests/eu_search_macros.c

Source group: `group-004722-96bb4756f4de`
Grouped report: `Docs/researches/groups/group-004722-96bb4756f4de_research.md`

## `sources/elfutils/tests/eu_search_macros.c`
Purpose: multithreaded macro-iteration stress test on a single CU offset. Important symbols: globals `dbg` and `cuoff`, `thread_work`, recursive `include`, and callback `mac` covering import/start-file/define cases. Dependencies/integration: `libdw`, `pthread`, CU offset supplied on the command line. Risk: concurrent recursive macro iteration on shared state is the core stress condition. Study note: this is the concurrency analogue of `dwarf-getmacros.c`.
