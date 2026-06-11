# Research: sources/bpf-next/tools/testing/ktest/compare-ktest-sample.pl

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/testing/ktest/compare-ktest-sample.pl`
- Purpose: compare options referenced by `ktest.pl` against keys present in `sample.conf`.
- Important symbols: regex extraction into `%opt` and `%samp`, output prefixes `opt =` and `samp =`.
- Dependencies: files `ktest.pl` and `sample.conf` in the working directory.
- Integration role: maintenance script for keeping sample configuration coverage aligned with implementation.
- Risks: regex-based extraction is heuristic and may miss dynamically constructed option names or produce false positives.
- Study notes: simple one-off consistency checker, not a parser for full config semantics.
