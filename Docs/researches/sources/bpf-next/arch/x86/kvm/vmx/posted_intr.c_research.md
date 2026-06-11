# Research: sources/bpf-next/arch/x86/kvm/vmx/posted_intr.c

Source group: `group-000943-746cf84549c4`
Grouped report: `Docs/researches/groups/group-000943-746cf84549c4_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/posted_intr.c`
- Purpose: manages VMX posted-interrupt descriptors, wakeup handling for blocked vCPUs, and VT-d IRQ remapping affinity updates.
- Important symbols: `vmx_vcpu_pi_load()` rebinds PI destination/vector on vCPU load and removes the vCPU from prior wakeup lists; `vmx_vcpu_pi_put()` chooses wakeup-vector vs suppress-notifications behavior on schedule-out; `pi_enable_wakeup_handler()` links blocking vCPUs into per-CPU wakeup lists; `pi_wakeup_handler()` wakes listed vCPUs when `POSTED_INTR_WAKEUP_VECTOR` fires; `vmx_pi_update_irte()` installs/removes PI affinity for IRQfd-backed host IRQs.
- Dependencies/config: depends on APICv enablement, in-kernel LAPIC, VT-d posted-interrupt support, `struct pi_desc` helpers from `asm/posted_intr.h`, and TDX predicates for interrupt-blocking rules.
- Integration role: this is the scheduling/runtime glue that makes APICv posted interrupts usable both for running guests and for blocked guests that must be explicitly awakened.
- Risks: correctness depends on per-CPU list locking with IRQs disabled, atomic `pi_desc->control` updates, and migration-safe removal from a previous CPU’s wakeup list; misordering can lose wakeups or leave stale list entries.
- Study notes: follow the sched-in/sched-out pairing: `vmx_vcpu_pi_put()` -> wakeup list/`NV` change, then `vmx_vcpu_pi_load()` -> list removal/destination restore.
