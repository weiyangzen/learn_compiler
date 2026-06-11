# Research: sources/bpf-next/tools/testing/selftests/kvm/mmu_stress_test.c

Source group: `group-004626-f8a382f24716`
Grouped report: `Docs/researches/groups/group-004626-f8a382f24716_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/mmu_stress_test.c`
- Purpose: multi-vCPU MMU stress test that exercises large-memory writes, MMU context reset, mprotect-to-read-only faults, recovery after re-enabling writes, and teardown of many memslots.
- Important symbols/config: guest phases in `guest_code()`, host/worker synchronization via `atomic_t rendezvous`, per-vCPU worker `vcpu_worker()`, `spawn_workers()`, `rendezvous_with_vcpus()`, CLI sizing of memory and slot geometry, and x86/arm64-specific fault-skipping logic after `EFAULT`.
- Dependencies/integration/risk/study notes: relies on guest sync ucalls, memfd-backed slot mapping, host `mprotect`, and KVM behavior on write faults to read-only userspace memory. Risks are explicitly arch-dependent: only x86/arm64 validate repeated fault skipping, x86 toggles `CR0.WP` to force MMU reset, and the test intentionally exits without full cleanup to exercise notifier release paths. Study the stage comments; they are the real test spec.
