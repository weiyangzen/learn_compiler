# Research: sources/bpf-next/arch/riscv/kvm/vcpu_insn.c

Source group: `group-000860-0232aa94ca88`
Grouped report: `Docs/researches/groups/group-000860-0232aa94ca88_research.md`

## `sources/bpf-next/arch/riscv/kvm/vcpu_insn.c`
- Purpose: emulates trapped virtual instructions, CSR accesses, WFI/WRS behavior, and MMIO load/store instructions.
- Important symbols: `struct insn_func` and `system_opcode_funcs[]` implement a small instruction-dispatch table; `struct csr_func` binds CSR ranges to in-kernel RMW handlers including AIA and PMU CSR support.
- CSR emulation: `csr_insn()` decodes `CSRR*` variants into `new_val`/`wr_mask`, tries in-kernel handlers first, and otherwise exits to userspace with `KVM_EXIT_RISCV_CSR`; `kvm_riscv_vcpu_csr_return()` writes back read results and advances `sepc`.
- Virtual/system instructions: `wfi_insn()` halts via `kvm_riscv_vcpu_wfi()` when unrunnable; `wrs_insn()` notifies KVM spin-wait handling; unknown system ops become injected illegal or virtual traps.
- MMIO emulation: `kvm_riscv_vcpu_mmio_load/store()` decode faulting instruction width/source-dest registers, try in-kernel `kvm_io_bus_read/write()`, and otherwise exit to userspace with populated `run->mmio`; `kvm_riscv_vcpu_mmio_return()` completes guest register writeback.
- Dependencies: guest register decode macros, unprivileged instruction fetch from `vcpu_exit.c`, KVM MMIO bus, and AIA/PMU CSR handlers.
- Integration role: handles `EXC_VIRTUAL_INST_FAULT` and MMIO fallback paths from the exit dispatcher.
- Risks/study notes: compressed-instruction handling is partial and often normalizes destination/source register fields before writeback; load-guest-page-fault during instruction fetch is intentionally retried by re-entering the guest.
