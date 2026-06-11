# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/nested_exceptions_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/nested_exceptions_test.c`
Exercises nested exception delivery morphing for queued/injected `#SS` in L2, including escalation to `#GP`, `#DF`, and finally nested triple-fault/`SHUTDOWN`, while also validating `KVM_{GET,SET}_VCPU_EVENTS` payload handling. The L1 guest sets exception intercept bitmaps, host alternates between `pending` and `injected` exception states with payload `SS_ERROR_CODE`, and helper assertions check the expected ucalls and nested exit metadata under SVM vs VMX. Depends on `KVM_CAP_EXCEPTION_PAYLOAD`, nested virt, and detailed vendor-specific error code semantics (`GP_ERROR_CODE_AMD` vs Intel). Risk is complexity and extremely architecture-specific behavior, but it documents a hard-to-test corner well.
