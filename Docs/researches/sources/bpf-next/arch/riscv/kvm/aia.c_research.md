# Research: sources/bpf-next/arch/riscv/kvm/aia.c

Source group: `group-000860-0232aa94ca88`
Grouped report: `Docs/researches/groups/group-000860-0232aa94ca88_research.md`

## `sources/bpf-next/arch/riscv/kvm/aia.c`
- Purpose: top-level RISC-V KVM AIA support for guest interrupt state, host guest-external-interrupt line allocation, per-CPU enable/disable, and global feature bring-up/teardown.
- Important symbols: `struct aia_hgei_control` tracks per-CPU HGEI ownership and free bitmap; `kvm_riscv_aia_nr_hgei`, `kvm_riscv_aia_max_ids`, and static key `kvm_riscv_aia_available` define runtime capability; `aia_hvictl_value()` encodes `HVICTL`.
- CSR/state handling: `kvm_riscv_vcpu_aia_load/put()` save/restore guest AIA CSRs via direct CSR access or NACL shared-memory CSR helpers; `kvm_riscv_vcpu_aia_get_csr/set_csr()` expose the guest AIA CSR struct as a flat register array with `array_index_nospec()`.
- Interrupt path: `kvm_riscv_vcpu_aia_has_interrupts()` combines pending virtual interrupt bits with IMSIC state; `kvm_riscv_vcpu_aia_update_hvip()` writes `HVIPH` on RV32 and programs `HVICTL` based on `IRQ_VS_EXT`.
- HGEI management: `kvm_riscv_aia_alloc_hgei/free_hgei()` allocate per-CPU guest interrupt files and derive VS-file MMIO VA/PA from IMSIC local config; `hgei_interrupt()` kicks owning VCPUs for asserted HGEI bits.
- Integration role: this is the coordinator between generic VCPU interrupt flow, the APLIC model, the IMSIC model, and host interrupt controller setup.
- Risks/study notes: many paths are split by `CONFIG_32BIT`; hardware vs emulation behavior depends on both `kvm_riscv_aia_available()` and `kvm_riscv_aia_initialized(kvm)`; HGEI release in `kvm_riscv_aia_disable()` deliberately drops the lock before IMSIC release to avoid lock-order issues.
