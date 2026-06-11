# Research: sources/bpf-next/arch/riscv/kvm/vcpu_fp.c

Source group: `group-000860-0232aa94ca88`
Grouped report: `Docs/researches/groups/group-000860-0232aa94ca88_research.md`

## `sources/bpf-next/arch/riscv/kvm/vcpu_fp.c`
- Purpose: floating-point guest state reset, save/restore, and one-reg accessors.
- Important symbols: `kvm_riscv_vcpu_fp_reset()` sets `SR_FS_INITIAL` or `SR_FS_OFF` depending on guest `F/D`; `kvm_riscv_vcpu_guest_fp_save/restore()` only touch state when `SR_FS` indicates use.
- Host/guest switching: host save/restore paths probe host support through `kvm_riscv_isa_check_host(D/F)` and use assembly helpers for `F` or `D` context.
- Register ABI: `kvm_riscv_vcpu_get_reg_fp()/set_reg_fp()` expose `fcsr` plus `f[0..31]` for `FP_F` or `FP_D`, with size checks and extension gating.
- Dependencies: host ISA probing from `isa.c`, `array_index_nospec()`, and assembly FP context helpers not shown here.
- Integration role: used by VCPU load/put and one-reg interfaces.
- Risks/study notes: RV32/RV64 size handling is enforced through `KVM_REG_SIZE`; the code is compiled only under `CONFIG_FPU`, so callers must tolerate absence.
