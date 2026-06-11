# Research: sources/bpf-next/tools/testing/selftests/kvm/s390/ucontrol_test.c

Source group: `group-004627-2608c4c4fd28`
Grouped report: `Docs/researches/groups/group-004627-2608c4c4fd28_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/s390/ucontrol_test.c`
- Purpose: kselftest-harness coverage for s390 user-controlled VMs: privileged VM creation, UCAS map/unmap, direct `kvm_run`/SIE-block handling, storage-key intercept handling, FLIC attrs, and rejected APIs.
- Key pieces: the `uc_kvm` fixture creates `KVM_VM_S390_UCONTROL`, mmaps both `kvm_run` and the SIE page, and maps UCAS memory; `uc_handle_exit_*()` decodes `KVM_EXIT_S390_UCONTROL` and `KVM_EXIT_S390_SIEIC`; dedicated tests cover register sync, segment-translation remapping, skey instruction handling, FLIC device attrs, and GSI routing rejection.
- Dependencies / risks / notes: requires `CAP_SYS_ADMIN` and `KVM_CAP_S390_UCONTROL`; this file uses raw ioctls more than helper abstractions and is sensitive to exact SIE intercept encodings and ucontrol semantics; unlike most selftests, it exercises the low-level VM control surface directly, so it is a good reference for ucontrol API behavior.
