# Research: sources/bpf-next/tools/perf/util/clockid.c

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/clockid.c`
- Purpose: parses perf `--clockid` options and reports textual clock names.
- Important symbols/config: static `clockids[]` alias map; `parse_clockid`; `clockid_name`; fallback definitions for `CLOCK_MONOTONIC_RAW`, `CLOCK_BOOTTIME`, `CLOCK_TAI`.
- Dependencies: `record_opts`, parse-options, `clock_getres`, and UI warning/debug infrastructure.
- Integration role: populates `record_opts.use_clockid`, selected `clockid`, and measured `clockid_res_ns` for perf recording.
- Risks: numeric parsing accepts arbitrary integer IDs and only validates via `clock_getres`; option cannot be set twice; warnings are user-facing but failures leave some state partially touched before reset of `use_clockid`.
- Study notes: accepted names include both canonical and short aliases (`monotonic`/`mono`, `realtime`/`real`).
