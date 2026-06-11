# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/ucall.c

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/ucall.c`
- Purpose: ARM64 backend for selftest ucalls using MMIO exits.
- Key symbols: guest-global `ucall_exit_mmio_addr`, `ucall_arch_init()`, `ucall_arch_get_ucall()`.
- Dependencies/integration: allocates a guest VA for the MMIO page with `vm_unused_gva_gap()`/`virt_map()`, stores the GPA in `vm->ucall_mmio_addr`, and later decodes `KVM_EXIT_MMIO` from `struct kvm_run`.
- Risks/study notes: the MMIO write contract is strict: write-only and exactly `sizeof(u64)`. This is one of several arch-specific ucall transports wrapped by common ucall logic elsewhere.
