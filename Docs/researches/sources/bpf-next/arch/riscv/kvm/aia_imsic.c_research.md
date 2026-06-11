# Research: sources/bpf-next/arch/riscv/kvm/aia_imsic.c

Source group: `group-000860-0232aa94ca88`
Grouped report: `Docs/researches/groups/group-000860-0232aa94ca88_research.md`

## `sources/bpf-next/arch/riscv/kvm/aia_imsic.c`
- Purpose: IMSIC backend for guest MSI delivery, supporting a software-resident interrupt file (`swfile`) and an optionally hardware-backed VS-file mapped through HGEI.
- Important symbols: `struct imsic_mrif` mirrors IMSIC EIP/EIE/EITHRESHOLD/EIDELIVERY state; `struct imsic` tracks MMIO device, MSI counts, VS-file placement, SW-file storage, and locking.
- CSR access helpers: macro-generated `imsic_eix_read/swap/write/set()` efficiently access `IMSIC_EIP*` and `IMSIC_EIE*` via `VSISELECT/VSIREG`; `imsic_mrif_rmw()` is the software register RMW engine.
- VS-file migration: `kvm_riscv_vcpu_aia_imsic_update()` moves a VCPU between CPUs, allocates a new HGEI-backed VS-file when possible, remaps guest GPA to that physical file, migrates state from old VS-file or SW-file, and updates `HSTATUS.VGEIN`.
- SW-file mode: `imsic_swfile_update()` OR-merges state into software memory and calls `imsic_swfile_extirq_update()` to reflect pending external interrupt state through `IRQ_VS_EXT`.
- Dependencies: relies on `kvm_riscv_aia_alloc_hgei/free_hgei()`, G-stage `ioremap/iounmap`, KVM MMIO bus registration, and cross-CPU execution via `on_each_cpu_mask()`.
- Integration role: this is the actual MSI sink for APLIC `GENMSI`, in-kernel MSI injection, guest CSR emulation, and hardware-accelerated delivery when host resources exist.
- Risks/study notes: concurrency is subtle around `vsfile_lock`, `swfile_extirq_lock`, and producer redirection during VS-file release; `guest_index` support is currently limited in `kvm_riscv_vcpu_aia_imsic_inject()` to guest index 0 and SETIPNUM writes only; there are explicit TODOs for IOMMU mapping maintenance.
