# Research: sources/bpf-next/arch/riscv/kvm/vcpu_sbi_replace.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/kvm/vcpu_sbi_replace.c`
- Purpose and integration: implements in-kernel replacements for TIME, IPI, RFENCE, and SRST SBI extensions. These are the core low-level virtualization services most guests expect.
- Key symbols/config/deps/risks: time uses `kvm_riscv_vcpu_timer_next_event()`, IPI uses hart-mask iteration and soft interrupts, RFENCE maps guest fence requests onto host-side `hfence` helpers, and SRST exits with `KVM_EXIT_SYSTEM_EVENT`. Study hart-mask/base semantics carefully; `hbase == -1UL` is special, and RFENCE intentionally rejects nested-virtualization HFENCE variants.
