# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-slice-hist.py

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-slice-hist.py`
- Purpose: offline trace analysis utility for rseq slice-extension activity from `trace-cmd` output.
- Important symbols: `load_kallsyms`, `pending`, `histograms`, `OnlineHarmonicMean`, and handlers `handle_start`, `handle_cancel`, `handle_expire`.
- Dependencies/integration: uses Python `tracecmd` bindings plus `/proc/kallsyms`; expects events `hrtimer_start`, `hrtimer_cancel`, and `hrtimer_expire_entry` in `trace.dat`.
- Risks: `handle_start` indexes `ksyms[...]` directly and can throw if a function address is missing; final print assumes every `comm` in `histograms` also has an `ohms[comm]`, which is false for purely expired buckets. Requires privileged symbol visibility on many systems.
- Study notes: useful companion to `slice_test.c`; it correlates timer lifetimes to slice behavior and treats expiration as a special `-1` bucket.
