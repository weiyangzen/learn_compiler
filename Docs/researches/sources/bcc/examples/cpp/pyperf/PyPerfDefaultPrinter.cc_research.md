# Research: sources/bcc/examples/cpp/pyperf/PyPerfDefaultPrinter.cc

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/cpp/pyperf/PyPerfDefaultPrinter.cc`
- Purpose: default sample consumer that resolves Python symbol IDs and prints sampled stacks plus optional thread/GIL diagnostics.
- Key symbols/config: sentinel strings (`[Lost Symbol]`, `[Truncated Stack]`, `[Stack Error]`, `[Non-Python Code]`) and three `std::map<int,const char*>` lookup tables decode enum values from `PyPerfType.h`.
- Integration/risk/study notes: depends on `PyPerfUtil::getSymbolMapping()` and `PyPerfSample`; treats `THREAD_STATE_THIS_THREAD_NULL`/`THREAD_STATE_BOTH_NULL` as non-Python stacks, counts lost symbols/truncated samples, and uses `.at()` on state maps, so enum skew between kernel/user definitions would throw rather than degrade.
