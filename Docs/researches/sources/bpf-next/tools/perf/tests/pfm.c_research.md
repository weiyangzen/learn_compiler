# Research: sources/bpf-next/tools/perf/tests/pfm.c

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/pfm.c`
- Purpose: validates `--pfm-events` parsing when libpfm4 support is compiled in.
- Important symbols/config: `count_pfm_events()` counts created evsels; `test__pfm_events()` checks flat event lists; `test__pfm_group()` checks grouped syntax like `{instructions,cycles}` and expected group counts.
- Dependencies/integration: gated by `HAVE_LIBPFM`; uses `parse_libpfm_events_option()` and `evlist__nr_groups()`.
- Risks/study notes: the tables intentionally include malformed/unknown strings (`stereolab`, broken braces) to pin parser behavior, so changes here can be compatibility-sensitive.
