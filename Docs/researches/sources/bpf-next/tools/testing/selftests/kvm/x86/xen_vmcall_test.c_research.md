# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/xen_vmcall_test.c

Source group: `group-004630-6552db5f0b15`
Grouped report: `Docs/researches/groups/group-004630-6552db5f0b15_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/xen_vmcall_test.c`
- Purpose: KVM selftest for x86 Xen/Hyper-V hypercall interception. It validates three guest-side paths: raw `vmcall`, Xen hypercall-page invocation, and Hyper-V hypercall-page invocation.
- Important symbols/config: `HCALL_REGION_GPA`/`HCALL_REGION_SLOT` reserve a 2-page guest region for hypercall stubs; `INPUTVALUE`, `ARGVALUE()`, and `RETVALUE` define the expected Xen HCALL payload/result; MSR constants (`XEN_HYPERCALL_MSR`, `HV_GUEST_OS_ID_MSR`, `HV_HYPERCALL_MSR`) drive guest setup.
- Core flow: `guest_code()` performs a direct `vmcall`, programs Xen and Hyper-V hypercall MSRs with `wrmsr`, then `call`s into the mapped hypercall pages. The host loop waits for `KVM_EXIT_XEN`, validates decoded arguments in `run->xen.u.hcall`, writes back `result`, and resumes until `UCALL_DONE`.
- Dependencies/integration: relies on KVM selftest helpers from `test_util.h`, `kvm_util.h`, `processor.h`, and `hyperv.h`; integrates with KVM capability probing via `kvm_check_cap(KVM_CAP_XEN_HVM)` and `KVM_XEN_HVM_CONFIG`.
- ABI/binary-relevant details: exercises register-based calling convention extraction, CPL/long mode reporting, Hyper-V page alignment handling, and shared `struct kvm_run` exit ABI.
- Risks: the test is architecture- and feature-specific; hard-coded GPA/MSR assumptions make it sensitive to KVM ABI drift; the Hyper-V assertion only checks invalid alignment status, not full Hyper-V semantics.
- Study notes: useful for understanding how KVM surfaces intercepted hypercalls to userspace and how guest register state maps into `KVM_EXIT_XEN_HCALL`.
