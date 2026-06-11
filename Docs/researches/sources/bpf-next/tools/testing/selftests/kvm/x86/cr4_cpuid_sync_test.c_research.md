# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/cr4_cpuid_sync_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/cr4_cpuid_sync_test.c`
Verifies runtime synchronization between `CR4.OSXSAVE` and CPUID `OSXSAVE`. The guest clears CR4 through a host-mediated I/O exit, executes `cpuid` entirely in inline asm to avoid AVX while OSXSAVE is off, and asserts CPUID bit clearing/restoration. Important pieces are `MAGIC_HYPERCALL_PORT`, `guest_code()`, and the host loop that edits `sregs.cr4`. Depends on KVM I/O exits, sregs accessors, and XSAVE support. Risk is very architecture-specific sequencing: correctness relies on no compiler-emitted AVX and on KVM updating CPUID dynamically after CR4 changes.
