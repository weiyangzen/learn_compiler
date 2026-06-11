# Research: sources/bpf-next/tools/testing/selftests/kvm/include/kvm_util.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/kvm_util.h`
- Purpose: main selftest utility API and data-model header. It defines core structs (`kvm_vm`, `kvm_vcpu`, `userspace_mem_region`, stats holders), guest-mode enums/shape encoding, ioctl wrappers, memory-region management, VM/vCPU lifecycle, dirty logging, stats access, IRQ routing, address translation, and arch hook points.
- Dependencies/integration: this is the hub every test includes; it pulls in `test_util.h`, Linux KVM headers, arch-specific `kvm_util_arch.h`, and `sparsebit.h`, then standardizes host-side access to KVM ioctls and guest memory layout.
- Risks/study: many helpers are ABI-sensitive (`KVM_*` ioctls, stats descriptors, guest_memfd, memory attributes). In the visible code, `kvm_for_each_vcpu` expects `vm->last_vcpu_id` and array-style `vm->vcpus[i]`, but `struct kvm_vm` here exposes `struct list_head vcpus` and no `last_vcpu_id`; that mismatch is a notable review point in this snapshot.
