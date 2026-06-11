# Research: sources/bpf-next/tools/testing/selftests/kvm/include/x86/mce.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/mce.h`
- Purpose: constant definitions for machine-check capability/status bits, bank limits, and CMCI control.
- Dependencies/integration: intended for MCE-focused x86 tests that need architectural bit names without pulling kernel internals. Risk/study: pure constants here; semantic correctness depends on consumers applying them to the right MSRs/registers.
