# Research: sources/bpf-next/drivers/dma-buf/selftest.c

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dma-buf/selftest.c`
- Purpose: provides the common selftest harness and module parameters for DMA-BUF selftests.
- Key symbols/config: generated `selftests[]` table from `selftests.h`, module params per test plus `st_filter`, `run_selftests()`, `__subtests()`, `apply_subtest_filter()`.
- Dependencies/integration: all concrete selftest translation units register through `selftests.h`; module init runs enabled tests in declaration order.
- Risks/study notes: if no individual test is enabled, all default to enabled. Filtering supports `caller/name` and negation syntax. Positive return values and `-ENOTTY` are treated as invalid selftest conventions.
