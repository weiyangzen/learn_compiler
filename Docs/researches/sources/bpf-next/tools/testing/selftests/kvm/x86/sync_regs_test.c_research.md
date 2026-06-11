# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/sync_regs_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/sync_regs_test.c`
Purpose: comprehensive test for `KVM_CAP_SYNC_REGS`, including valid/invalid masks, dirty/valid synchronization semantics, and concurrent races while KVM processes synced state. Important symbols: `TEST_SYNC_FIELDS`, racer threads `race_events_inj_pen`, `race_events_exc`, `race_sregs_cr4`, `race_sync_regs()`, and multiple harness subtests exercising read/set/clear semantics. Dependencies/integration: uses `run->kvm_valid_regs`, `run->kvm_dirty_regs`, `run->s.regs.*`, and `KVM_TRANSLATE` to stress MMU validation. Risks/study notes: `compare_sregs()` and `compare_vcpu_events()` are empty, so the strongest checks are on regs plus race survivability; the file is still valuable as ABI documentation for sync-reg behavior and error returns.
