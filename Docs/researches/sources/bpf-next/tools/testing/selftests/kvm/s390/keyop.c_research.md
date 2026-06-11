# Research: sources/bpf-next/tools/testing/selftests/kvm/s390/keyop.c

Source group: `group-004627-2608c4c4fd28`
Grouped report: `Docs/researches/groups/group-004627-2608c4c4fd28_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/s390/keyop.c`
- Purpose: exercises s390 storage-key UAPIs: bulk get/set (`GET_SKEYS` / `SET_SKEYS`) and per-page `KVM_S390_KEYOP` operations (`RRBE`, `ISKE`, `SSKE`), including staged fault-in behavior.
- Key pieces: `_get_skeys()`, `set_skeys()`, and `do_keyop()` wrap the ioctls; `fault_in_buffer()` optionally faults each page into the vCPU at specific points; `test_init()`, `test_rrbe()`, `test_iske()`, and `test_sske()` compare actual vs expected key arrays across all pages and across multiple fault-in locations.
- Dependencies / risks / notes: depends on `KVM_CAP_S390_KEYOP`, `KVM_CAP_S390_UCONTROL`, and storage-key semantics such as the low bit always clearing; tests are host-side only and use a barebones VM, so correctness hinges on ioctl behavior, not guest execution; study the `expected[]` transformations, especially how `RRBE` should clear only the referenced bit.
