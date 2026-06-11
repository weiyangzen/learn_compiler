# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/riscv/processor.c

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/riscv/processor.c`
- Purpose: RISC-V architecture backend for page-table creation, SATP/MMU programming, vCPU initialization, exception routing, SBI helpers, and vector-table installation.
- Key symbols: page-table helpers (`pte_addr()`, `pte_index()`), mapping functions (`virt_arch_pgd_alloc()`, `virt_arch_pg_map()`, `addr_arch_gva2gpa()`), vCPU flows (`riscv_vcpu_mmu_setup()`, `vm_arch_vcpu_add()`), exception routing (`route_exception()`), SBI helpers (`sbi_ecall()`, `guest_sbi_probe_extension()`), and guest-mode detection (`riscv64_get_satp_mode()`).
- Dependencies/integration: integrates with `guest_modes.c`, RISC-V assembly handlers, and KVM one-reg accessors. Secondary vCPUs are explicitly powered on via `KVM_SET_MP_STATE`.
- Risks/study notes: SATP mode validation is strict against host-reported maximum mode. Default unexpected traps go through a selftests SBI extension instead of MMIO, which is the notable arch-specific ucall/exception path difference.
