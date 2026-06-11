# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/vcpu_width_config.c

Source group: `group-004623-27cca8a3cc19`
Grouped report: `Docs/researches/groups/group-004623-27cca8a3cc19_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/vcpu_width_config.c`
Purpose: checks that `KVM_ARM_VCPU_INIT` permits uniform EL1 width per VM and rejects mixed 32/64-bit vCPU configurations. Important symbols: `add_init_2vcpus()`, `add_2vcpus_init_2vcpus()`, and use of `KVM_ARM_VCPU_EL1_32BIT` in `features[0]`. Dependencies/integration: depends on `KVM_CAP_ARM_EL1_32BIT`, barebones VM creation, and direct `KVM_ARM_VCPU_INIT` ioctls. Risks/study notes: the test is intentionally narrow; it validates creation/init ordering effects, not guest execution or mixed-width runtime behavior.
