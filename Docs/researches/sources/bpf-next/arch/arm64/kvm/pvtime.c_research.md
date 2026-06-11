# Research: sources/bpf-next/arch/arm64/kvm/pvtime.c

Source group: `group-000739-10556196d780`
Grouped report: `Docs/researches/groups/group-000739-10556196d780_research.md`

## `sources/bpf-next/arch/arm64/kvm/pvtime.c`
Purpose: guest paravirtual stolen-time support.

Important symbols/configuration:
- `kvm_update_stolen_time()`: accumulates `current->sched_info.run_delay` into guest `struct pvclock_vcpu_stolen_time`.
- `kvm_hypercall_pv_features()`: exposes `ARM_SMCCC_HV_PV_TIME_*` support.
- `kvm_init_stolen_time()`: initializes the guest shared structure and resets the baseline.
- Attr API: `kvm_arm_pvtime_set_attr()/get_attr()/has_attr()` for `KVM_ARM_VCPU_PVTIME_IPA`.

Dependencies/integration:
- Uses guest memory access helpers under `srcu`, PV clock ABI layout, and SMCCC hypercall definitions.

Risks:
- Feature only exists if `sched_info_on()` is enabled.
- IPA must be 64-byte aligned and inside a valid memslot.
- Update path silently skips on guest-memory access failure.

Study notes:
- Very self-contained: one shared GPA, one hypercall feature check, one periodic update.
