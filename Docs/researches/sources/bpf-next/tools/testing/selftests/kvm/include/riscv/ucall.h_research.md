# Research: sources/bpf-next/tools/testing/selftests/kvm/include/riscv/ucall.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/riscv/ucall.h`
- Purpose: RISC-V ucall transport using `KVM_EXIT_RISCV_SBI`; guest ucalls invoke `sbi_ecall()` on the selftests experimental SBI extension.
- Dependencies/integration: depends on `processor.h` and `sbi.h`; unlike MMIO-based arches, no per-VM MMIO address initialization is needed here (`ucall_arch_init()` is empty). Risk/study: host-side ucall decoding must distinguish this synthetic SBI exit reason from ordinary SBI traffic.
