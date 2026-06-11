# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_reloc.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_reloc.c`
- Purpose: main CO-RE relocation test matrix. It defines a large declarative `test_cases[]` catalog covering kernel/module/flavors/nesting/arrays/primitives/modifiers/bitfields/size/type-based/type-id/enum relocation scenarios, then `run_core_reloc_tests()` opens target object files, optionally runs `bpftool gen min_core_btf`, attaches tracepoints, triggers execution, and compares output bytes.
- Dependencies/integration: heavy use of `progs/core_reloc_types.h`, `bpf_testmod`, raw `.bss` mmap, local/target BTF parsing via `btf__parse()`, and helper setup callbacks like `setup_type_id_case_success()`. Risks/study notes: central ABI-oriented test harness with many failure-mode expectations; output validation is bytewise, so struct packing and test fixture definitions are the core artifact to study.
