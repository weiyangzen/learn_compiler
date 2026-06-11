# Research: sources/bpf-next/tools/lib/subcmd/subcmd-util.h

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/subcmd/subcmd-util.h`
Purpose: common allocation and fatal-reporting helpers for subcmd code. Important symbols: `die()`, `zfree`, growth macros `alloc_nr` / `ALLOC_GROW`, `xrealloc`, `astrcatf`, and `astrcat`. Dependencies/integration: included almost everywhere in `subcmd`; wraps libc allocation/string formatting with fatal-on-error behavior. Risks/study notes: these helpers intentionally abort on allocation failures, which simplifies callers but makes the library unsuitable where recoverable errors are required.
