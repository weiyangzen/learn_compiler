# Research: sources/bpf-next/arch/riscv/kvm/vcpu_onereg.c

Source group: `group-000860-0232aa94ca88`
Grouped report: `Docs/researches/groups/group-000860-0232aa94ca88_research.md`

## `sources/bpf-next/arch/riscv/kvm/vcpu_onereg.c`
- Purpose: implements the RISC-V KVM one-reg ABI for config/core/CSR/timer/FP/vector/ISA/SBI state and register enumeration.
- Important symbols: `kvm_riscv_vcpu_setup_isa()` seeds guest ISA from host-supported and policy-allowed extensions; `kvm_riscv_vcpu_{get,set}_reg_*()` families cover each register class.
- Config/core/CSR handling: config writes are mostly blocked after first run; core registers map guest GPRs plus `pc` and privilege mode; CSR access includes general CSR, AIA CSR, and Smstateen subsets, with `sip` specially translated to/from `hvip`.
- ISA handling: single-extension and bitmap-style multi-extension interfaces are supported; setters enforce host support and enable/disable policy from `isa.c`, and are generally only mutable before first run.
- Enumeration: `kvm_riscv_vcpu_num_regs()` and `kvm_riscv_vcpu_copy_reg_indices()` build the ABI-visible register list dynamically based on enabled extensions like `SSAIA`, `SMSTATEEN`, FP, and vector.
- Dependencies: FP/vector/timer/SBI register helpers, AIA CSR helpers, host ISA policy checks, and user-copy APIs.
- Integration role: primary register ABI used by `KVM_{GET,SET}_ONE_REG` and `KVM_GET_REG_LIST`.
- Risks/study notes: config/ISA mutability is tightly tied to `vcpu->arch.ran_atleast_once`; vector register sizes are variable and encoded from `vlenb`.
