# Research: sources/bpftrace/tests/resource_analyser.cpp

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/resource_analyser.cpp`
Purpose: validates `CreateResourcePass()` output and some diagnostic failures. Important symbols: overloaded `test()` helpers run parse + type resolve + resource analysis, optionally extracting `bpftrace.resources`; assertions cover histogram/lhist map consistency, `printf`/`print` argument sizing, on-stack-limit suppression, and `non_map_print_args` ordering. Dependencies/integration: uses mock `BPFtrace` config (`on_stack_limit`) and no external type metadata. Risks/study notes: resource sizing is sensitive to format-string lowering and struct layout assumptions; failures here often signal stack-usage regressions rather than parsing bugs.
