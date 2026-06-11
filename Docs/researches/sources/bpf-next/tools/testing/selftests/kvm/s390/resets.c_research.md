# Research: sources/bpf-next/tools/testing/selftests/kvm/s390/resets.c

Source group: `group-004627-2608c4c4fd28`
Grouped report: `Docs/researches/groups/group-004627-2608c4c4fd28_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/s390/resets.c`
- Purpose: verifies s390 normal, initial, and clear reset semantics against deliberately dirtied vCPU state and pending interrupts.
- Key pieces: `guest_code_initial()` dirties CRs, GPRs, FPRs, ACRs, then exits via `diag 0x501`; `inject_irq()` plants an emergency interrupt; `assert_normal()`, `assert_initial()`, and `assert_clear()` encode which state must be preserved or cleared for each reset type, using both sync-regs and explicit GET_* ioctls.
- Dependencies / risks / notes: depends on `KVM_CAP_S390_VCPU_RESETS` for normal/clear tests, on IRQ-state ioctls, and on exact register defaults such as `GBEA` and `PFAULT_TOKEN`; the main study value is the reset matrix: normal reset clears transient runtime state, initial reset restores architected initial state, and clear reset additionally zeroes general/access/floating/vector state.
