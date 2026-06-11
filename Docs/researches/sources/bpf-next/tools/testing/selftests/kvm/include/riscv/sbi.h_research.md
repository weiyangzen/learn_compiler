# Research: sources/bpf-next/tools/testing/selftests/kvm/include/riscv/sbi.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/riscv/sbi.h`
- Purpose: RISC-V SBI definitions for base/PMU extensions, experimental selftest extension IDs, return codes, PMU event/counter metadata, snapshot buffer layout, and `sbi_ecall()`/probe/version helpers.
- Dependencies/integration: paired with `riscv/ucall.h` and PMU tests so guest code can exit or query SBI features via standard calling conventions. Risk/study: `KVM_RISCV_SELFTESTS_SBI_EXT` deliberately consumes the end of the experimental range; interoperability depends on host KVM reserving the same ID.
