# Research: sources/bpf-next/tools/perf/tests/hists_link.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/hists_link.c`
- Purpose: validates matching and linking of histogram entries between two events, including creation of dummy paired entries.
- Key symbols: `fake_common_samples` represent entries that should pair across both hists; `fake_samples[2][5]` add per-evsel unique samples; `validate_match()` checks `hists__match`, and `validate_link()` checks `hists__link` semantics, pair counts, and dummy-entry behavior.
- Dependencies/integration: uses `hists__add_entry` directly rather than iterator helpers, then runs collapse/resort before match/link; depends on common fake machine/symbol fixture.
- Risks/study notes: the assertions encode nuanced pair semantics: leader hists may contain unmatched and dummy entries, but “other” hists must pair every entry; one collapsed duplicate in the second hist is explicitly part of the expected counts.
