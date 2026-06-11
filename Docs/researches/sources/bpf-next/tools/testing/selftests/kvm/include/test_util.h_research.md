# Research: sources/bpf-next/tools/testing/selftests/kvm/include/test_util.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/test_util.h`
- Purpose: generic selftest support header for assertions, logging, SIGBUS expectation, file I/O helpers, time math, guest RNG, backing-source parsing, alignment helpers, and string/clocksource utilities.
- Dependencies/integration: foundational include for nearly every file; it ties KVM tests into kselftest, provides `TEST_ASSERT`/`TEST_REQUIRE`, and carries shared environment/backing-memory abstractions.
- Risks/study: many helpers are host-runtime-sensitive (`/sys`, hugepage config, clocksource, NUMA balancing). The guest RNG globals are mutable shared state, which matters for deterministic tests and x86 forced-emulation paths.
