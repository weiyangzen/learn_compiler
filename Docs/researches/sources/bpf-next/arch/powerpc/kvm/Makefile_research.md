# Research: sources/bpf-next/arch/powerpc/kvm/Makefile

Source group: `group-000827-210c00e4079b`
Grouped report: `Docs/researches/groups/group-000827-210c00e4079b_research.md`

## `sources/bpf-next/arch/powerpc/kvm/Makefile`
- Purpose: Build graph for PowerPC KVM objects, split across common, BookE, Book3S PR/HV, builtin real-mode pieces, and optional interrupt backends.
- Important symbols/config:
  - Shared include path: `ccflags-y := -Ivirt/kvm -Iarch/powerpc/kvm`.
  - Base common objects: `powerpc.o`, `emulate_loadstore.o`.
  - Separate aggregates for `kvm-e500`, `kvm-e500mc`, `kvm-pr-y`, `kvm-hv-y`, `kvm-book3s_64-module-objs`, and builtin `kvm-book3s_64-builtin-objs-*`.
  - Conditional features wire in XICS/XIVE, TCE/IOMMU, TM, UV guest memory, timing, tests.
  - `obj-y += $(kvm-book3s_64-builtin-objs-y)` means some 64-bit handler code is built-in even when KVM itself is modular.
  - Disables KASAN for `CONFIG_PPC_BOOK3S_64` because real-mode KVM paths are incompatible.
- Dependencies/integration:
  - Mirrors Kconfig splits precisely; good map for locating PR vs HV vs builtin entry code.
- Risks:
  - Builtin/module split is subtle; handler code may exist even when a user expects everything inside `kvm.ko`.
- Study notes:
  - Use this file to understand code ownership by execution mode before reading implementation files.
