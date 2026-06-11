# Research: sources/bpf-next/tools/perf/arch/arm/include/arch-tests.h

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm/include/arch-tests.h`
- Purpose: ARM test-suite declaration header.
- Important symbols: `extern struct test_suite *arch_tests[];`
- Dependencies: `struct test_suite` defined elsewhere.
- Integration role: lets perf test harness discover ARM-specific suites.
- Risks/study notes: intentionally minimal.
