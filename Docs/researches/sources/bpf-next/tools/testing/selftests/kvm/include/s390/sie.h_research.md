# Research: sources/bpf-next/tools/testing/selftests/kvm/include/s390/sie.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/s390/sie.h`
- Purpose: userspace mirror of the kernel’s `kvm_s390_sie_block`, including dense flag/exit-code definitions and packed/aligned layout for SIE control/state.
- Dependencies/integration: consumed by s390 tests and debug helpers to inspect `kvm_run`/SIE state without kernel-private headers. Risk/study: this is explicit ABI mirroring; any kernel layout drift breaks tests in non-obvious ways, so the packed/aligned definition is the key thing to audit.
