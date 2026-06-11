# Research: sources/bpf-next/tools/testing/selftests/kvm/s390/debug_test.c

Source group: `group-004627-2608c4c4fd28`
Grouped report: `Docs/researches/groups/group-004627-2608c4c4fd28_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/s390/debug_test.c`
- Purpose: checks s390 guest single-step behavior across program and supervisor-call interruptions, including cases that involve userspace/KVM emulation paths.
- Key pieces: `test_step_int_1()` builds a VM, patches lowcore new-PSW slots, enables `KVM_GUESTDBG_SINGLESTEP`, and enters the guest; small inline assembly snippets trigger specific events (`diag`, `iske`, `lctl`, `svc`, invalid op); `test_step_pgm_diag()` additionally injects a program interrupt with `KVM_S390_IRQ`.
- Dependencies / risks / notes: depends on lowcore layout constants, SIE intercept codes, and guest debug UAPI; hardcoded PSW and intercept expectations make it architecture-ABI specific; the core integration point is verifying that emulation paths do not consume the debug trap that should land in userspace as `KVM_EXIT_DEBUG`.
