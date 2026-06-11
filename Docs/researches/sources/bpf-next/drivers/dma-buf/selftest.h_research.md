# Research: sources/bpf-next/drivers/dma-buf/selftest.h

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dma-buf/selftest.h`
- Purpose: declares the selftest entry points and the subtest helper interface.
- Key symbols/config: generated function prototypes from `selftests.h`, `struct subtest`, `subtests()` macro, `SUBTEST(x)`.
- Dependencies/integration: used by each `st-*` file and by the harness.
- Risks/study notes: the macro-driven registration means test naming in `selftests.h` is ABI-like for module parameters and logging.
