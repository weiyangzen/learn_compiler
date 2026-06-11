# Research: sources/bpf-next/arch/riscv/kvm/vcpu_sbi_sta.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/kvm/vcpu_sbi_sta.c`
- Purpose and integration: implements SBI steal-time accounting and exposes state registers for the configured shared-memory GPA. Runtime updates happen through `kvm_riscv_vcpu_record_steal_time()`.
- Key symbols/config/deps/risks: `kvm_sbi_sta_steal_time_set_shmem()` validates 64-byte alignment, zeroes the guest structure with `kvm_vcpu_write_guest()`, and stores `current->sched_info.run_delay` deltas. Study the guest-memory access pattern in `record_steal_time()`; it assumes the 64-byte structure stays within one page and disables the feature on bad HVA translation.
