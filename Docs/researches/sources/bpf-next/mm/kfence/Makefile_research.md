# Research: sources/bpf-next/mm/kfence/Makefile

Source group: `group-004002-acc9844e4789`
Grouped report: `Docs/researches/groups/group-004002-acc9844e4789_research.md`

## `sources/bpf-next/mm/kfence/Makefile`
- Purpose: build rules for KFENCE core, report path, and optional KUnit tests.
- Important symbols/config: `obj-y := core.o report.o`; `obj-$(CONFIG_KFENCE_KUNIT_TEST) += kfence_test.o`; `CFLAGS_kfence_test.o := -fno-omit-frame-pointer -fno-optimize-sibling-calls`.
- Dependencies: KUnit test stack traces need preserved frame chains and call sites, hence custom CFLAGS.
- Integration role: ensures only core/report are always built, while tests are config-gated.
- Risks: test expectations depend on symbolized stack traces, so removing these CFLAGS would likely break report-matching logic.
- Study notes: `CONTEXT_ANALYSIS := y` appears repository/build-system specific; visible effect in this snippet is just metadata, not kernel logic.
