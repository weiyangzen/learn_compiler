# Research: sources/bpf-next/tools/tracing/rtla/src/osnoise_hist.c

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/osnoise_hist.c`
- Purpose: histogram mode for osnoise, using tracefs histogram support plus userspace aggregation/printing.
- Important symbols/config: `osnoise_hist_data`, per-CPU bucket arrays, tracefs histogram object on `osnoise:sample_threshold`, CLI knobs for bucket size, entries, headers, summaries, and threshold actions.
- Dependencies/integration: builds on `osnoise_apply_config()`, `hist_main_loop()`, `tracefs_hist_*()` APIs, and shared action/event parsing.
- Risks/study notes: output is derived from parsed histogram text, not a structured API; `--trace` adds a threshold trace-output action, so trace saving is tied to stop conditions rather than ordinary completion.
