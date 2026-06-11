# Research: sources/bpf-next/arch/riscv/kvm/vcpu_pmu.c

Source group: `group-000860-0232aa94ca88`
Grouped report: `Docs/researches/groups/group-000860-0232aa94ca88_research.md`

## `sources/bpf-next/arch/riscv/kvm/vcpu_pmu.c`
- Purpose: guest PMU virtualization built on Linux perf events plus synthetic firmware counters, including SBI PMU operations, HPM CSR emulation, overflow interrupt injection, and snapshot support.
- Important symbols: `struct kvm_pmu`/`struct kvm_pmc` are assumed from headers; `hw_event_perf_map[]` translates SBI hardware events to perf IDs; `kvm_riscv_pmu_overflow()` injects `IRQ_PMU_OVF`.
- Counter model: fixed counters get reserved indices and widths; programmable hardware counters are allocated from the remaining HW range; firmware counters occupy a separate synthetic range starting at `num_hw_ctrs`.
- Perf integration: `kvm_pmu_create_perf_event()` builds a pinned, guest-filtered perf event; `pmu_ctr_read()` merges accumulated software value with live perf counts; stop/start/config APIs manipulate `perf_event_enable/disable` and sample periods.
- SBI surface: implements counter enumeration/info, event probing, config-match, start/stop, snapshot shared memory setup, and firmware counter reads; `kvm_riscv_vcpu_read_hpm()` backs trapped `hpmcounter` CSR reads.
- Dependencies: host `SSCOFPMF`, perf RISC-V PMU helpers, SBI PMU ABI constants, guest interrupt injection, and guest memory access helpers.
- Integration role: supplies both guest SBI PMU virtualization and in-kernel handling for PMU CSR traps.
- Risks/study notes: PMU virtualization is disabled unless host privilege-mode filtering is available; counter index 1 is skipped because time is not serviced through perf here; snapshot handling trusts guest-provided shared-memory addresses after guest-memory read/write validation.
