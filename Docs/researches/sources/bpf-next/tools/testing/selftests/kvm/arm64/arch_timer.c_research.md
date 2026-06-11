# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/arch_timer.c

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/arch_timer.c`
- Purpose: arm64 guest/VM implementation for timer IRQ testing of virtual and physical timers using both CVAL and TVAL programming paths.
- Important symbols: `enum guest_stage`, `guest_configure_timer_action()`, `guest_validate_irq()`, `guest_irq_handler()`, `guest_run_stage()`, `test_vm_create()`.
- Dependencies/integration: plugs into the common `kvm/arch_timer.c` driver through `test_vm_create()`/`test_vm_cleanup()`; depends on GIC, timer, descriptor-table, and `sync_global_to_guest()` helpers.
- Integration role: builds a VGICv3 VM, installs guest IRQ handlers, optionally programs counter offsets with `KVM_ARM_SET_COUNTER_OFFSET`, and exposes timer IRQ numbers plus `test_args` to the guest.
- Risks: timing-sensitive assertions depend on `timer_err_margin_us`; global counter-offset support is conditional on `KVM_CAP_COUNTER_OFFSET`.
- Study notes: `guest_validate_irq()` is the key semantic check: correct IRQ, timer condition met, `ISTATUS` set, and iteration count advances.
