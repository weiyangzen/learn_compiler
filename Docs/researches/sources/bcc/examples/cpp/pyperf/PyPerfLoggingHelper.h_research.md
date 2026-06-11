# Research: sources/bcc/examples/cpp/pyperf/PyPerfLoggingHelper.h

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/cpp/pyperf/PyPerfLoggingHelper.h`
- Purpose: exposes the verbosity API used by `PyPerfUtil.cc` and related code.
- Key symbols/config: just `setVerbosity(uint64_t)` and `logInfo(uint64_t, const char*, ...)`.
- Integration/risk/study notes: header is intentionally small; all behavior is in the implementation.
