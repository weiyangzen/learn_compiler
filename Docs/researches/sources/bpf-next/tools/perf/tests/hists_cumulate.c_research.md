# Research: sources/bpf-next/tools/perf/tests/hists_cumulate.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/hists_cumulate.c`
- Purpose: verifies histogram sorting and callchain child-period accumulation under four modes: plain, callchain-only, cumulate-only, and both.
- Key symbols: static `fake_samples` and `fake_callchains` define the workload; `add_hist_entries()` resolves samples into `hist_entry_iter` using either `hist_iter_normal` or `hist_iter_cumulative`; `do_test()` compares RB-tree output against expected `struct result` and `struct callchain_result`.
- Dependencies/integration: uses `setup_fake_machine()` fixture, `parse_event("cpu-clock")`, sorting/callchain registration, and histogram collapse/output resort paths.
- Risks/study notes: expected outputs encode perf’s current sort order and callchain flattening details, including cycle handling (`xmalloc -> malloc -> xmalloc`); `TODO` comments note incomplete validation for multi-child callchain trees.
