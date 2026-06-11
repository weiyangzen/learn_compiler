# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/smaller_maxphyaddr_emulation_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/smaller_maxphyaddr_emulation_test.c`
Purpose: verifies KVM behavior when guest `MAXPHYADDR` is smaller than host and an emulated instruction touches a guest-physical address illegal to the guest but legal to hardware. Important symbols: `MAXPHYADDR`, `guest_code(bool tdp_enabled)`, manual PTE bit injection with `BIT_ULL(MAXPHYADDR)`, and TDP-specific handling of `flds` emulation failure. Dependencies/integration: uses `flds_emulation.h`, `KVM_CAP_SMALLER_MAXPHYADDR`, `KVM_CAP_EXIT_ON_EMULATION_FAILURE`, and selftest page-table helpers. Risks/study notes: outcome intentionally diverges by MMU mode: TDP expects userspace-visible emulation failure, shadow MMU expects guest `#PF(RSVD)`.
