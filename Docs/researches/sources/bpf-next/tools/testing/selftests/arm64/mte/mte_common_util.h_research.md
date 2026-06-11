# Research: sources/bpf-next/tools/testing/selftests/arm64/mte/mte_common_util.h

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/mte/mte_common_util.h`
- Purpose/role: public interface for the MTE helpers plus small inline test-framework adapters for pass/fail/skip handling and allocation validation.
- Key symbols/deps/risks: defines `enum mte_mem_type`, `enum mte_mode`, `struct mte_fault_cxt`, and prototypes for allocation/tag/signal/setup helpers and assembly entry points. Study note: `evaluate_test()`, `check_allocated_memory()`, and `check_allocated_memory_range()` encode common kselftest result policy and are central to how callers treat setup failures.
