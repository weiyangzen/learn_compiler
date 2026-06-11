# Research: sources/bpf-next/arch/riscv/kvm/vcpu_sbi_system.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/kvm/vcpu_sbi_system.c`
- Purpose and integration: implements the suspend-to-RAM SBI extension path that mostly validates state, records reset resume parameters, then forwards the actual suspend operation to userspace.
- Key symbols/config/deps/risks: `kvm_sbi_ext_susp_handler()` checks suspend type, requires supervisor-origin (`SR_SPP`), validates the resume address HVA, and denies suspend unless all other vCPUs are stopped. It is `default_disabled`, so study both enablement and the userspace dependency.
