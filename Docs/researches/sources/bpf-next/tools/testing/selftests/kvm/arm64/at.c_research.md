# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/at.c

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/at.c`
- Purpose: tests KVM’s emulation of `AT` translation instructions in EL2&0 and EL1&0 regimes, with and without hardware access-flag update support.
- Important symbols: `test_at_insn` macro, `test_at()`, `guest_code()`, `handle_sync()`, `ptep_hva`, `CLEAR_ACCESS_FLAG`.
- Dependencies/integration: requires `KVM_CAP_ARM_EL2`; manipulates guest and host page tables via `virt_map()`, `virt_get_pte_hva_at_level()`, and `vm_mem_region_reload()`.
- Integration role: guest requests host to clear stage-1 access flag and reload the PT memslot so KVM may need the slow path; then executes `AT` and validates `PAR_EL1`.
- Risks: relies on precise page-table/access-flag state and on disabling stage-2 before EL1 tests; speculative AF setting is explicitly mitigated but still central to determinism.
- Study notes: `copy_el2_to_el1()` plus `HCR_EL2`/`VTCR_EL2` manipulation explains how the same stage-1 context is reused across EL2 and EL1 tests.
