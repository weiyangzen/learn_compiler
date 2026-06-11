# Research: sources/bpf-next/arch/riscv/kvm/vcpu_vector.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/kvm/vcpu_vector.c`
- Purpose and integration: manages guest/host vector context reset/save/restore and exposes vector CSRs/registers through `KVM_ONE_REG`. It only compiles vector save/restore support under `CONFIG_RISCV_ISA_V`.
- Key symbols/config/deps/risks: vector enablement is tracked in guest `sstatus` (`SR_VS_*`), vector data storage is dynamically allocated in `kvm_riscv_vcpu_alloc_vector_context()`, and register addressing is centralized in `kvm_riscv_vcpu_vreg_addr()`. Study the `vlenb` invariants and the separation between compile-time vector support and per-vCPU ISA availability.
