# Research: sources/bpf-next/arch/arm64/kvm/vgic-sys-reg-v3.c

Source group: `group-000740-bb3b0e9d93d9`
Grouped report: `Docs/researches/groups/group-000740-bb3b0e9d93d9_research.md`

## `sources/bpf-next/arch/arm64/kvm/vgic-sys-reg-v3.c`
Userspace-facing sysreg accessor table for VGICv3/vGIC EL1/EL2 CPU interface registers.

- Purpose: expose/restorable virtual GIC CPU interface state through KVM register/device APIs.
- Important symbols/configuration: `set/get_gic_ctlr`, `set/get_gic_pmr`, `set/get_gic_bpr{0,1}`, `set/get_gic_grpen{0,1}`, APR helpers, `set/get_gic_sre`, `set/get_gic_ich_*`, and `gic_v3_icc_reg_descs[]`. `attr_to_id()` maps VGIC device attributes to one-reg encodings.
- Dependencies: `vgic_get_vmcr()` / `vgic_set_vmcr()`, `vgic_v3_max_apr_idx()`, global `kvm_vgic_global_state.ich_vtr_el2`, sysreg descriptor machinery from `sys_regs.h`, and NV visibility checks.
- Integration role: bridges KVM device ioctls for VGIC CPU sysregs to the generic sysreg userspace access helpers (`kvm_sys_reg_{get,set}_user`), with special validation for architecturally constrained fields.
- Risks: migration/state restore ABI is here; field validation must match hardware capabilities exactly. EL2 register exposure is hidden unless NV is enabled, so userspace tooling must cope with dynamic register sets.
- Study notes: compare this table with trap-time handling in `sys_regs.c`: this file is about save/restore/userspace, not guest trap emulation.
