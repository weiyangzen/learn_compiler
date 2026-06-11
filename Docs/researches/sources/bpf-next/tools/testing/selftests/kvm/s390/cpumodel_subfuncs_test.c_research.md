# Research: sources/bpf-next/tools/testing/selftests/kvm/s390/cpumodel_subfuncs_test.c

Source group: `group-004627-2608c4c4fd28`
Grouped report: `Docs/researches/groups/group-004627-2608c4c4fd28_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/s390/cpumodel_subfuncs_test.c`
- Purpose: compares CPU subfunction bitmaps returned by KVM’s CPU-model ioctl with direct machine-query instructions executed in userspace.
- Key pieces: `get_cpu_machine_subfuntions()` fetches `struct kvm_s390_vm_cpu_subfunc`; each `test_*_asm_block()` emits the corresponding query instruction (`PLO`, `KM*`, `KIMD`, `KDSA`, `SORTL`, `DFLTCC`, `PFCR`, etc.); `testlist[]` ties each bitmap to its facility bit and expected byte-array size.
- Dependencies / risks / notes: depends on `facility.h` for `test_facility()` and raw s390 instruction encodings; the test assumes KVM currently exposes unmasked machine query data, which the comment calls out as an implementation detail; for study, start with `testlist[]`, because it is the matrix of instruction family, backing bitmap, and facility gate.
