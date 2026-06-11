# Research: sources/bpf-next/tools/perf/tests/hists_common.h

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/hists_common.h`
- Purpose: declares the fake histogram fixture API and the canonical fake address layout.
- Key symbols/config: constants define fake PIDs, map base addresses, symbol offsets/lengths, and precomputed fake instruction pointers such as `FAKE_IP_PERF_MAIN` and `FAKE_IP_KERNEL_PAGE_FAULT`.
- Dependencies/integration: comments document the synthetic process/DSO/symbol matrix that all histogram tests depend on; exports `setup_fake_machine()`, `print_hists_in()`, and `print_hists_out()`.
- Risks/study notes: the address math is part of the test contract; any change here cascades into multiple expected-result tables across the histogram tests.
