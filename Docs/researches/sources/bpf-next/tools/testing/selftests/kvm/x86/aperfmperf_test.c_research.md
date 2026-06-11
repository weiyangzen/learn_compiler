# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/aperfmperf_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/aperfmperf_test.c`
Validates `KVM_CAP_X86_DISABLE_EXITS` with `KVM_X86_DISABLE_EXITS_APERFMPERF`: guest `rdmsr(MSR_IA32_APERF/MPERF)` should return host counters when exits are disabled, including nested L2 paths via SVM/VMX. Key pieces are `guest_read_aperf_mperf()`, `guest_no_aperfmperf()` for the unsupported-by-default sanity check, `/dev/cpu/<cpu>/msr` host reads, and the main loop that brackets each guest value between `host_*_before` and `host_*_after`. Depends on selftest KVM helpers plus nested helpers in `svm_util.h`/`vmx.h`. Risk areas are host permission requirements for `/dev/cpu/*/msr`, timing assumptions in monotonic counter comparisons, and Intel-vs-AMD nested setup differences.
