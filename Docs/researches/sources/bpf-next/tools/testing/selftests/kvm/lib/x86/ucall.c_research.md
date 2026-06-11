# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/x86/ucall.c

Source group: `group-004626-f8a382f24716`
Grouped report: `Docs/researches/groups/group-004626-f8a382f24716_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/x86/ucall.c`
- Purpose: x86 implementation of architecture-specific ucall transport using a PIO exit on port `0x1000`.
- Important symbols/config: `UCALL_PIO_PORT`, `ucall_arch_do_ucall()`, `ucall_arch_get_ucall()`, and the explicit “HORRIFIC_L2_UCALL_CLOBBER_HACK” that saves/restores registers around the `in` instruction.
- Dependencies/integration/risk/study notes: plugs into `ucall_common.c` and KVM’s x86 `KVM_EXIT_IO` path. Major risk is its reliance on a nested-VMX register-clobber workaround; if guest/host assumptions change, ucalls from L2 are fragile. Study this if debugging mysterious guest sync/assert failures under nested x86.
