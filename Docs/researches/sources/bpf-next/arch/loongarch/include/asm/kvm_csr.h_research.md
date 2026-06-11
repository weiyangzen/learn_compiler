# Research: sources/bpf-next/arch/loongarch/include/asm/kvm_csr.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/kvm_csr.h`
Guest CSR access layer for KVM. It wraps `gcsrrd/gcsrwr/gcsrxchg`, generates a large set of guest-CSR read/write helpers, exposes save/restore macros against `struct loongarch_csrs`, and declares IOCSR emulation. Integration is guest world-switch and CSR virtualization; the main study point is the split between direct hardware guest CSR access and software CSR shadow state.
