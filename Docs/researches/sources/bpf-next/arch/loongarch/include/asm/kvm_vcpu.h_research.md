# Research: sources/bpf-next/arch/loongarch/include/asm/kvm_vcpu.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/kvm_vcpu.h`
Operational helpers and prototypes for LoongArch KVM vCPUs. It defines guest interrupt bit meanings, IRQ-line field packing, MMIO completion hooks, FPU/LSX/LASX/LBT ownership entry points, timer helpers, and inline queue/dequeue/register-access/PV-feature helpers. Integration is the per-vCPU execution surface; study it with `kvm_host.h` and interrupt-controller headers to understand injection flow.
