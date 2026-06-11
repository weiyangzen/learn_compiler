# Research: sources/bcc/examples/cpp/pyperf/PyPerfSampleProcessor.h

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/cpp/pyperf/PyPerfSampleProcessor.h`
- Purpose: abstract processing interface for post-profile sample handling.
- Key symbols/config: pure virtual `processSamples(const std::vector<PyPerfSample>&, PyPerfUtil*)`.
- Integration/risk/study notes: lets `PyPerfUtil::profile()` stay output-format agnostic; no virtual destructor is declared, so owning via base pointer would need care.
