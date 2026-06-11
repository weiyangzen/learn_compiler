# Research: sources/bpf-next/tools/perf/pmu-events/make_legacy_cache.py

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/make_legacy_cache.py`
- Purpose: synthesizes legacy cache event JSON aliases and deprecation metadata, then prints the result as JSON.
- Important symbols: static tables `hw_cache_id`, `hw_cache_op`, `hw_cache_result`; `add_event()` encodes `LegacyCacheCode` as cache/op/result bitfields.
- Dependencies: only `json`; event semantics depend on perf legacy hardware-cache encodings.
- Integration role: helper generator for producing compatibility event definitions rather than hand-maintaining a large alias matrix.
- Risks: output is intentionally redundant and deprecates many aliases; `LLC`/`L2` naming is knowingly confusing and explicitly marked deprecated; branch aliases are skipped to avoid collision with hardware events.
- Study notes: the script’s nested loops show the full alias expansion strategy and the deprecation policy for non-canonical spellings.
