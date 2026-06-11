# Research: sources/bpf-next/arch/riscv/kvm/aia_device.c

Source group: `group-000860-0232aa94ca88`
Grouped report: `Docs/researches/groups/group-000860-0232aa94ca88_research.md`

## `sources/bpf-next/arch/riscv/kvm/aia_device.c`
- Purpose: KVM device API surface for AIA, handling userspace configuration, address programming, initialization, and APLIC/IMSIC attribute dispatch.
- Important symbols: `aia_create()` flips `kvm->arch.aia.in_kernel`; `aia_config()` validates mode, ID/source counts, and address geometry parameters; `aia_init()` performs the real irqchip instantiation.
- Configuration rules: writes are rejected after initialization; HW-accelerated/auto modes require non-zero host HGEI lines; IDs/sources/group/hart/guest geometry are range-checked against `kvm_riscv_aia_max_ids` and KVM ABI limits.
- IMSIC address math: `aia_imsic_ppn()` normalizes away hart/guest/group bits to ensure all VCPUs share a consistent base; `aia_imsic_hart_index()` derives the logical hart index embedded in the IMSIC GPA.
- Dependencies: uses `copy_{from,to}_user()`, `kvm_device_attr`, `kvm_riscv_aia_aplic_*`, and `kvm_riscv_aia_imsic_rw_attr()/has_attr()`.
- Integration role: userspace must drive this file’s ABI before AIA-backed VCPU execution works; it bridges KVM device ioctls to the internal AIA/APLIC/IMSIC implementations.
- Risks/study notes: `aia_create()` rejects creation after any VCPU has run once; `aia_init()` partially initializes APLIC before iterating VCPUs and explicitly unwinds IMSIC/APLIC state on failure.
