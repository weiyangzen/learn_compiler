# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/ucall_common.c

Source group: `group-004626-f8a382f24716`
Grouped report: `Docs/researches/groups/group-004626-f8a382f24716_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/ucall_common.c`
- Purpose: architecture-neutral guest-to-host “ucall” transport built around a per-VM shared pool of `struct ucall` slots, with arch-specific signaling hooks.
- Important symbols/config: `struct ucall_header`, `ucall_init()`, `ucall_alloc()/ucall_free()`, `ucall_assert()`, `ucall_fmt()`, variadic `ucall()`, `get_ucall()`, and `GUEST_UCALL_FAILED` sentinel for allocation failure.
- Dependencies/integration/risk/study notes: depends on `kvm_util.h`, `ucall_common.h`, bitmap/atomic primitives, and arch glue `ucall_arch_*()`. Integration role is fundamental: most guest tests report `GUEST_SYNC`, `GUEST_DONE`, `GUEST_ASSERT`, and printf-like data through this layer. Risk is bounded slot count (`KVM_MAX_VCPUS`) and dependence on correct per-vCPU slot release; failed allocation deliberately forces a special host-visible failure path.
