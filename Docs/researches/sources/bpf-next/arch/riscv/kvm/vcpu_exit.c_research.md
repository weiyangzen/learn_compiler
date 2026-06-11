# Research: sources/bpf-next/arch/riscv/kvm/vcpu_exit.c

Source group: `group-000860-0232aa94ca88`
Grouped report: `Docs/researches/groups/group-000860-0232aa94ca88_research.md`

## `sources/bpf-next/arch/riscv/kvm/vcpu_exit.c`
- Purpose: dispatches guest exits/traps, resolves G-stage page faults, supports unprivileged guest memory reads for emulation, and redirects traps back into the guest when appropriate.
- Important symbols: `gstage_page_fault()` resolves guest page faults either as MMIO emulation or as G-stage mappings via `kvm_riscv_mmu_map()`; `kvm_riscv_vcpu_trap_redirect()` writes VS trap CSRs and rewrites guest PC/state.
- Trap policy: illegal/misaligned/access faults are usually redirected back to guest supervisor mode if `HSTATUS.SPV` indicates a virtualized supervisor context; breakpoints exit to userspace as `KVM_EXIT_DEBUG`.
- Guest-memory emulation helper: `kvm_riscv_vcpu_unpriv_read()` temporarily swaps `HSTATUS` and `STVEC`, executes `HLV*`/`HLVX*` instructions, and captures faults through `__kvm_riscv_unpriv_trap`.
- Dependencies: MMU mapping code, MMIO helpers from `vcpu_insn.c`, SBI dispatch, and NACL-aware CSR helpers.
- Integration role: terminal stage of the VCPU run loop after raw trap capture in `vcpu.c`.
- Risks/study notes: fault address reconstruction uses `(htval << 2) | (stval & 0x3)` for guest page faults; error cases log detailed trap and guest CSR state.
