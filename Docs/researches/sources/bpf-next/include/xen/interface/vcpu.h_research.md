# Research: sources/bpf-next/include/xen/interface/vcpu.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/interface/vcpu.h`
- Purpose: VCPU management ABI for initialization, bring-up/down, runstate/time sharing, timers, vcpu_info relocation, and NMI delivery.
- Important symbols: `VCPUOP_*`, `struct vcpu_runstate_info`, `RUNSTATE_*`, `vcpu_register_runstate_memory_area`, timer structs, `vcpu_register_vcpu_info`, `vcpu_get_physid`, `vcpu_register_time_memory_area`.
- Dependencies/integration: paired with `__HYPERVISOR_vcpu_op`; shares types with `xen/interface/xen.h` (`vcpu_time_info`, `vcpu_info`).
- Risks: some operations are explicitly asynchronous (`VCPUOP_down`); shared-memory registration semantics differ by architecture and address type. The union fields in registration structs are ABI-sensitive.
- Study notes: this is central for stolen-time/runstate plumbing in Linux Xen support.
