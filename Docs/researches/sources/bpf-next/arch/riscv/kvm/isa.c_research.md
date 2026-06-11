# Research: sources/bpf-next/arch/riscv/kvm/isa.c

Source group: `group-000860-0232aa94ca88`
Grouped report: `Docs/researches/groups/group-000860-0232aa94ca88_research.md`

## `sources/bpf-next/arch/riscv/kvm/isa.c`
- Purpose: translation and policy layer between KVM’s RISC-V ISA extension IDs and the host/kernel extension namespace, plus guest enable/disable policy checks.
- Important symbols: `kvm_isa_ext_arr[]` maps KVM extension indices to `RISCV_ISA_EXT_*`; `kvm_riscv_base2isa_ext()` reverses single-letter base-extension lookup.
- Host probing: `__kvm_riscv_isa_check_host()` validates an extension and returns the guest-visible base extension ID; `SMNPM` is special-cased to probe host `SSNPM`.
- Policy: `kvm_riscv_isa_enable_allowed()` blocks guest `H`, gates `SSCOFPMF` on host `SSAIA`, gates `SVADU` on host young-bit hardware support, and defers vector policy to `riscv_v_vstate_ctrl_user_allowed()`.
- Disable policy: `kvm_riscv_isa_disable_allowed()` marks many architectural or always-on extensions as non-disableable, allows `SSAIA` disable only with `SMSTATEEN`, and constrains `SVADE` disable to hosts that support `SVADU`.
- Integration role: used by VCPU setup and one-reg ISA configuration code to ensure guest-visible ISA is host-backed and policy-compliant.
- Risks/study notes: this file is policy-heavy rather than mechanism-heavy; callers must distinguish KVM extension IDs from guest/base extension IDs.
