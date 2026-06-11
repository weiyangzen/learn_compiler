# Research: sources/bpf-next/tools/perf/arch/arm64/include/arch-tests.h

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm64/include/arch-tests.h`
- Purpose: arm64 perf test declarations.
- Important symbols: forward `struct test_suite`, `test__cpuid_match()`, `extern struct test_suite *arch_tests[]`.
- Dependencies: test harness definitions.
- Integration role: header for arch-local test registration and direct test prototype use.
- Risks/study notes: exposes only CPUID test explicitly.
