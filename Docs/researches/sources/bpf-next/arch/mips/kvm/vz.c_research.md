# Research: sources/bpf-next/arch/mips/kvm/vz.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/kvm/vz.c`
Purpose: core KVM/MIPS VZ backend for hardware-assisted guest execution on MIPS, including guest CP0 virtualization, timer handling, guest-exit emulation, TLB/GuestID management, and KVM one-reg exposure.

Important symbols/configuration: `kvm_vz_callbacks` is the central vtable exported as `kvm_mips_callbacks`; per-CPU state is tracked in `last_vcpu[]`, `last_exec_vcpu[]`, and `kvm_vz_guest_vtlb_size`; Config register write filters are split into guest/user masks (`kvm_vz_config*_guest_wrmask`, `*_user_wrmask`); timer switching is handled by `kvm_vz_should_use_htimer`, `kvm_vz_acquire_htimer`, `kvm_vz_lose_htimer`, `kvm_vz_restore_timer`, `kvm_vz_save_timer`; guest exit decoders are `kvm_trap_vz_handle_gpsi/gsfc/hc/...`; register ABI is surfaced through `kvm_vz_num_regs`, `kvm_vz_copy_reg_indices`, `kvm_vz_get_one_reg`, `kvm_vz_set_one_reg`.

Dependencies/integration: tightly coupled to MIPS CP0 helpers/macros, KVM core (`struct kvm_vcpu`, `struct kvm_mips_callbacks`), VZ-only CPU feature flags (`cpu_has_vz`, `cpu_has_guestid`, `cpu_has_guestctl2`, EVA, MSA, FPU, Loongson options), guest TLB helpers, and KVM timer/MMIO emulation paths. It is effectively the architecture backend selected when VZ is present.

Risks: very stateful code with heavy reliance on precise CP0 ordering/hazards and preemption/IRQ disabling; timer hard/soft handoff has race-avoidance logic that is easy to regress; guest TLB sizing and GuestID versioning depend on per-CPU symmetry; several paths intentionally expose/deny config bits based on runtime feature detection; unsupported guest exits fall back to internal-error host exits.

Study notes: read in layers: callbacks table, guest-exit handlers, timer virtualization, GVA->GPA translation/EVA logic, one-reg ABI, then vcpu load/put/run and GuestID/TLB lifecycle. Loongson-specific branches materially change behavior.
