# Research: sources/bpf-next/tools/testing/selftests/kvm/s390/sync_regs_test.c

Source group: `group-004627-2608c4c4fd28`
Grouped report: `Docs/researches/groups/group-004627-2608c4c4fd28_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/s390/sync_regs_test.c`
- Purpose: validates `KVM_CAP_SYNC_REGS` on s390, including invalid bit rejection, readback fidelity, dirty-bit semantics, and optional `diag318` propagation.
- Key pieces: guest loops on `diag 0x501` while incrementing `r11`; `TEST_SYNC_FIELDS` selects `GPRS`, `ACRS`, `CRS`, and `DIAG318`; helpers compare `kvm_run->s.regs` against `KVM_GET_REGS` / `KVM_GET_SREGS` and test both accepted and invalid `kvm_valid_regs` / `kvm_dirty_regs` combinations.
- Dependencies / risks / notes: requires `KVM_CAP_SYNC_REGS`; exact SIE interception fields are asserted, so this is tightly tied to current exit behavior; study the distinction between `kvm_valid_regs` (what userspace wants refreshed) and `kvm_dirty_regs` (what userspace wants written back) because that is the entire contract under test.
