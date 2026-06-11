# Research: sources/bpf-next/arch/riscv/kvm/main.c

Source group: `group-000860-0232aa94ca88`
Grouped report: `Docs/researches/groups/group-000860-0232aa94ca88_research.md`

## `sources/bpf-next/arch/riscv/kvm/main.c`
- Purpose: module-level KVM bring-up/teardown for RISC-V, including host capability checks, nested acceleration init, G-stage mode detection, AIA init, vendor quirks, and KVM core registration.
- Important symbols: static key `kvm_riscv_vsstage_tlb_no_gpa`; `kvm_riscv_setup_vendor_features()` enables it for a specific Andes AX66 signature.
- CPU virtualization hooks: `kvm_arch_enable_virtualization_cpu()` enables NACL, programs delegation/counter CSRs, clears `HVIP`, and enables AIA; the disable path clears guest-visible interrupt/delegation state before disabling NACL.
- Init flow: requires hypervisor extension, SBI >= 0.2, and SBI RFENCE; probes NACL first, then G-stage mode, VMID support, and AIA.
- Dependencies: `kvm_riscv_nacl_*`, `kvm_riscv_gstage_mode_detect()`, `kvm_riscv_aia_init()`, SBI helpers, and KVM core `kvm_init()/kvm_exit()`.
- Integration role: this is the architecture entry point that decides whether the rest of the KVM/RISC-V stack is usable and which optional acceleration paths are active.
- Risks/study notes: teardown order matters (`aia_exit` before `nacl_exit`); vendor quirk only affects VS-stage TLB sanitization behavior later in `tlb.c`.
