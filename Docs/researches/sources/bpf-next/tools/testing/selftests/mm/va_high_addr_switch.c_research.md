# Research: sources/bpf-next/tools/testing/selftests/mm/va_high_addr_switch.c

Source group: `group-004637-4ec490624ac9`
Grouped report: `Docs/researches/groups/group-004637-4ec490624ac9_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/va_high_addr_switch.c`
- Purpose: exercises `mmap()` placement semantics around the “high address switch” boundary used on supported 5-level-address-space architectures.
- Important symbols/config: address markers `ADDR_MARK_128TB/256TB`, `HIGH_ADDR_128TB/256TB`; runtime-built `testcases` and `hugetlb_testcases`; `testcases_init()` adjusts thresholds for arm64 LPA2-related layout differences; `run_test()` validates returned addresses and faults them in with `memset()`.
- Dependencies/integration: uses `vm_util.h` for hugepage sizing and `kselftest.h` for return codes; hugetlb cases are optionally triggered by the wrapper script.
- Risks/study notes: architecture gating is explicit in `supported_arch()` and `high_address_present()`; success criteria vary by testcase (`low_addr_required`, `keep_mapped`) and intentionally model both hint-based and `MAP_FIXED` behavior.
