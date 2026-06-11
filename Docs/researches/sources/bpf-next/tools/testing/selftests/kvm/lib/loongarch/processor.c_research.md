# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/loongarch/processor.c

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/loongarch/processor.c`
- Purpose: LoongArch architecture backend for page-table setup, exception handler registration, vCPU register/CSR setup, and guest argument passing.
- Key symbols: `invalid_pgtable[]`, `virt_populate_pte()`, `virt_arch_pg_map()`, `route_exception()`, `loongarch_vcpu_setup()`, `vm_arch_vcpu_add()`, `vcpu_arch_set_entry_point()`.
- Dependencies/integration: pairs with `exception.S`; uses KVM LoongArch register namespaces (`KVM_REG_LOONGARCH_*`) and CSR programming to define paging geometry, exception vectors, TLB parameters, and per-vCPU IDs.
- Risks/study notes: page-table handling seeds every unused level with an “invalid child” page, which is a distinctive design versus zero/unallocated PTEs. Guest mode support is very narrow here: only 16K-page LoongArch modes shown in the switch are accepted.
