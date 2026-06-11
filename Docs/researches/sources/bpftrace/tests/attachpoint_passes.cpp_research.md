# Research: sources/bpftrace/tests/attachpoint_passes.cpp

Source group: `group-004699-dce87e5b12ae`
Grouped report: `Docs/researches/groups/group-004699-dce87e5b12ae_research.md`

## `sources/bpftrace/tests/attachpoint_passes.cpp`
- Purpose: exercises both attachpoint parsing and semantic checking passes across many probe syntaxes.
- Key symbols: helper `test()` pipelines `CreateParsePass()`, `CreateParseAttachpointsPass()`, and sometimes `CreateCheckAttachpointsPass()` through `ast::PassManager`; fixtures gate DWARF-specific source-location uprobe tests and architecture-specific watchpoint cases.
- Integration/risk/study notes: this is a high-value grammar/validation suite covering iter probes, uprobe language tags, DWARF `@file:line[:col]` forms, unsafe kprobe-by-address, probe aliases, benchmark/self/rawtracepoint/watchpoint/profile/interval/hardware/software rules. Risks are environment-sensitive behavior behind `HAVE_LIBDW`, host arch checks, and mock assumptions about function/module catalogs.
