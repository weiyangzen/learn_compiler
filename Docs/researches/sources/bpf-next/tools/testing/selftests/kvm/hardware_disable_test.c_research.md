# Research: sources/bpf-next/tools/testing/selftests/kvm/hardware_disable_test.c

Source group: `group-004623-27cca8a3cc19`
Grouped report: `Docs/researches/groups/group-004623-27cca8a3cc19_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/hardware_disable_test.c`
Purpose: stress reproducer for crashes around `kvm_arch_hardware_disable` and unregistering user return notifiers. Important symbols: `run_test()`, `run_vcpu()`, `sleeping_thread()`, `wait_for_child_setup()`, and a parent loop that repeatedly forks, waits for setup, delays randomly, and SIGKILLs the child. Dependencies/integration: uses 4 vCPUs, many extra threads, semaphores shared across fork, and repeated VM/vCPU creation with busy guest code. Risks/study notes: this is a probabilistic crash reproducer, not a deterministic logic test; it assumes vCPU threads never exit normally; the child is intentionally killed mid-flight after setup to provoke teardown races.
