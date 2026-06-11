# Research: sources/bpf-next/arch/arm64/kvm/vgic/vgic.c

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic.c`
Core ARM64 KVM VGIC runtime: IRQ lookup/refcounting for SPIs/LPIs/private IRQs, injection (`kvm_vgic_inject_irq()`), physical IRQ mapping, AP-list sorting/migration, LR packing, and guest entry/exit state sync (`kvm_vgic_sync_hwstate()`, `kvm_vgic_flush_hwstate()`). It depends on `vgic.h`, tracepoints, KVM core, xarray/RCU/refcounting, and v2/v3/v5 backend helpers; integration-wise it is the main control path between devices, guest-visible virtual interrupts, and hardware CPU interface state. Main risks are strict lock ordering/IRQ-disable requirements, LPI lifetime handling via deferred release, retry-heavy races when moving IRQs across VCPUs, and subtle LR overflow/nested virtualization behavior; study the AP-list lifecycle, `vgic_target_oracle()`, and the save/fold/prune/flush sequence first.
