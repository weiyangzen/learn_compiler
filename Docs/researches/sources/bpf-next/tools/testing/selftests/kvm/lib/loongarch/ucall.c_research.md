# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/loongarch/ucall.c

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/loongarch/ucall.c`
- Purpose: LoongArch MMIO-based ucall transport, structurally matching the ARM64 variant.
- Key symbols: guest-global `ucall_exit_mmio_addr`, `ucall_arch_init()`, `ucall_arch_get_ucall()`.
- Dependencies/integration: allocates and maps a dedicated MMIO GPA/VA pair and recognizes the corresponding `KVM_EXIT_MMIO`.
- Risks/study notes: same strict assumptions as ARM64: write exit only, exact `u64` payload, and per-VM guest global storage.
