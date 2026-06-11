# Research: sources/bpf-next/arch/riscv/kvm/vmid.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/kvm/vmid.c`
- Purpose and integration: allocates and rolls guest-stage VMIDs, including global versioning and whole-system guest TLB invalidation on rollover. It is the VMID side of guest-stage address-space tagging.
- Key symbols/config/deps/risks: globals `vmid_version`, `vmid_next`, `vmid_bits`, and `vmid_lock` coordinate allocation; `kvm_riscv_gstage_vmid_detect()` probes hardware by writing `HGATP`. Study the rollover path in `kvm_riscv_gstage_vmid_update()`: once VMIDs exhaust, all online CPUs receive global guest TLB flushes and all vCPUs get `KVM_REQ_UPDATE_HGATP`.
