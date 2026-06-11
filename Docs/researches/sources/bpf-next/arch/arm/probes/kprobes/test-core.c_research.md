# Research: sources/bpf-next/arch/arm/probes/kprobes/test-core.c

Source group: `group-000718-380f1359265a`
Grouped report: `Docs/researches/groups/group-000718-380f1359265a_research.md`

## `sources/bpf-next/arch/arm/probes/kprobes/test-core.c`
- Purpose: shared kprobes test harness, API smoke tests, decode-table consistency checks, coverage accounting, scenario generation, and optional benchmarks.
- Important symbols: `run_api_tests()`, `test_kprobe()`, `test_kretprobe()`, benchmarking helpers, `table_test()`, `coverage_start()/coverage_add()/coverage_end()`, `kprobes_test_case_start()`, `kprobes_test_case_end()`, `run_all_tests()`.
- Dependencies: core kprobe APIs, ARM/Thumb decode tables, many helpers from `test-core.h`, and architecture decode behavior like `is_writeback()` and Thumb width detection.
- Integration role: the entire test subsystem funnels through here. It validates decode-table structure before running test cases, compares probed vs unprobed execution, and enforces register-form coverage against decode metadata.
- Risks: coverage logic depends on decode-table `type_regs` semantics matching runtime decoders; harness mutates live register state and stack-backed memory, so small ISA-semantic mistakes can produce confusing diffs; benchmark numbers include probe overhead only, not broader system noise control.
- Study notes: especially valuable for understanding how probe correctness is defined here: equivalence between native execution and probed execution under many CPSR/ITSTATE scenarios.
