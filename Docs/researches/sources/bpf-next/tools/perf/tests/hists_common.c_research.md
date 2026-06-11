# Research: sources/bpf-next/tools/perf/tests/hists_common.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/hists_common.c`
- Purpose: shared fixture builder and debug printer for histogram-oriented tests.
- Key symbols: `setup_fake_machine()` synthesizes three fake threads, mmaps, DSOs, and symbol tables from static arrays; `print_hists_in()` and `print_hists_out()` dump collapsed/input and output RB trees respectively.
- Dependencies/integration: builds on `machine__findnew_thread`, `machine__process_mmap_event`, `machine__findnew_dso`, `symbol__new`, and `symbols__insert`; consumed by `hists_cumulate`, `hists_filter`, `hists_link`, and `hists_output`.
- Risks/study notes: the fake world is intentionally tiny and deterministic; error cleanup only deletes threads, so this helper assumes broader machine teardown happens in callers.
