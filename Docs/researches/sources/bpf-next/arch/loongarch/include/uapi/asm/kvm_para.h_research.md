# Research: sources/bpf-next/arch/loongarch/include/uapi/asm/kvm_para.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/uapi/asm/kvm_para.h`
- Purpose/keys: paravirt CPUCFG emulation region and KVM feature bits (`IPI`, `STEAL_TIME`, `PREEMPT`, userspace-configurable extioi/hcall bits).
- Deps/role: guest-visible paravirtualization ABI via `cpucfg`.
- Risks/notes: range `0x40000000..0x400000ff` is reserved semantic space; guest/kernel/hypervisor must agree exactly.
