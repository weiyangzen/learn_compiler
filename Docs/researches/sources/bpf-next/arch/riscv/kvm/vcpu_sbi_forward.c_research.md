# Research: sources/bpf-next/arch/riscv/kvm/vcpu_sbi_forward.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/kvm/vcpu_sbi_forward.c`
- Purpose and integration: declares pure forwarding-only SBI extension descriptors for experimental, vendor, debug console (`DBCN`), and proxy/multiplex (`MPXY`) IDs. No per-extension logic exists here beyond range/default policy.
- Key symbols/config/deps/risks: all handlers point to `kvm_riscv_vcpu_sbi_forward_handler`; `DBCN` and `MPXY` are `default_disabled`. The file matters as registry data: enablement policy lives here, real behavior lives in userspace.
