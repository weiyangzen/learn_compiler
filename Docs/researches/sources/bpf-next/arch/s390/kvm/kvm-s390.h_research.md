# Research: sources/bpf-next/arch/s390/kvm/kvm-s390.h

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/kvm/kvm-s390.h`
- Purpose: central s390 KVM internal header. It defines lightweight helpers/macros used across intercept, interrupt, PV, VSIE, PCI, and debug paths, plus the public cross-file function declarations for the s390 KVM submodules.
- Important symbols: `kvm_s390_fpu_store/load()` switch between classic FP and vector register save/restore; `KVM_EVENT`/`VM_EVENT`/`VCPU_EVENT`/`KVM_UV_EVENT` standardize debug output; CPU-state helpers (`kvm_s390_set/clear/test_cpuflags`, `is_vcpu_stopped`, `is_vcpu_idle`); instruction decode helpers (`kvm_s390_get_base_disp_*`, `kvm_s390_get_regs_rre`); PSW/feature helpers (`kvm_s390_set_psw_cc`, `test_kvm_facility`, `test_kvm_cpu_feat`); PV helpers like `__kvm_s390_pv_destroy_page()`.
- Dependencies: pulls in generic KVM headers plus s390 facility/SCLP/processor headers and local `dat.h`, `gmap.h`. Many helpers assume `vcpu->arch.sie_block`, `vcpu->run`, and s390 low-level primitives exist and are valid.
- Integration role: this is the glue header for the whole `arch/s390/kvm` subtree. It exposes the module boundaries: `interrupt.c`, `intercept.c`, `priv.c`, `vsie.c`, `sigp.c`, `diag.c`, `pv.c`, `guestdbg.c`, and PCI/GISA-related code.
- Risks: many helpers directly manipulate SIE-block fields and decode instruction parameter blocks (`ipb`) by bit slicing; misuse would create subtle architectural bugs. Several helpers have lock/context assumptions embedded in comments only, especially PV page destruction and bulk VCPU block/unblock helpers.
- Study notes: follow this header first when reading s390 KVM because it defines the vocabulary: SIE block access, facility gating, guest prefix management, program interrupt injection, PV lifecycle entry points, and GISA/GIB hooks.
