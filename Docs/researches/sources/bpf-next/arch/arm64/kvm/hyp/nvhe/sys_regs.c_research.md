# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/sys_regs.c

Source group: `group-000737-4c5140e6d8a0`
Grouped report: `Docs/researches/groups/group-000737-4c5140e6d8a0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/sys_regs.c`
- Purpose: protected-VM sysreg policy layer that synthesizes sanitized ID registers and handles trapped system register accesses inside EL2.
- Important symbols/config: cached sanitized host feature registers `id_aa64*`; feature restriction tables `pvmid_*`; `kvm_init_pvm_id_regs()` materializes guest ID register values; `pvm_sys_reg_descs[]` classifies sysregs as hyp-handled, host-handled, or restricted; `kvm_handle_pvm_sysreg()`/`kvm_handle_pvm_restricted()` are the runtime dispatchers.
- Dependencies/integration: used from protected guest exit handling in `switch.c`; depends on KVM sysreg descriptor machinery from `../../sys_regs.h` and feature predicates like `vm_has_sve()`/`vm_has_ptrauth()`.
- Risks/study notes: the table must remain strictly sorted and unique (`kvm_check_pvm_sysreg_table()` enforces this); protected VMs default to deny/UNDEF for anything not explicitly listed; host-handled sysregs are intentionally punted back out of EL2.
