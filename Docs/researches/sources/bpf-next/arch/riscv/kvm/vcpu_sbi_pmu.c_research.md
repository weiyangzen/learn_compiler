# Research: sources/bpf-next/arch/riscv/kvm/vcpu_sbi_pmu.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/kvm/vcpu_sbi_pmu.c`
- Purpose and integration: dispatches SBI PMU calls into KVM PMU helpers for counter enumeration, configuration, start/stop, firmware counter reads, shared-memory snapshots, and event info. It is only active when the PMU backend has finished init.
- Key symbols/config/deps/risks: `kvm_sbi_ext_pmu_probe()` exposes `kvpmu->init_done`; handler builds 64-bit values from register pairs on `CONFIG_32BIT`. Study the contract that helper failures may return Linux errors to exit the ioctl loop, while some PMU operational failures are expected to be converted into SBI errors instead of forcing userspace exits.
