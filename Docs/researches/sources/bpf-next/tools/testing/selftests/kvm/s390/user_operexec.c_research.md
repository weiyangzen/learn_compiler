# Research: sources/bpf-next/tools/testing/selftests/kvm/s390/user_operexec.c

Source group: `group-004627-2608c4c4fd28`
Grouped report: `Docs/researches/groups/group-004627-2608c4c4fd28_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/s390/user_operexec.c`
- Purpose: verifies opt-in forwarding of operation exceptions to userspace for instruction `0x0000` and a generic operation-exception opcode.
- Key pieces: tiny guest payloads emit `.word 0x0000` or `.word 0x0807`; tests enable `KVM_CAP_S390_USER_INSTR0` and/or `KVM_CAP_S390_USER_OPEREXEC` after vCPU creation and assert `KVM_EXIT_S390_SIEIC` with `ICPT_OPEREXC` and the expected `ipa`.
- Dependencies / risks / notes: requires at least `KVM_CAP_S390_USER_INSTR0`; coverage is intentionally narrow and focuses on enablement semantics plus exit reporting, not full recovery/injection flows; the combined test also shows `USER_OPEREXEC` is a superset for the zero instruction and that capability order is irrelevant.
