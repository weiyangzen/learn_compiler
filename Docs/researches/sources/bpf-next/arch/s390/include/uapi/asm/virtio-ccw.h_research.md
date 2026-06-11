# Research: sources/bpf-next/arch/s390/include/uapi/asm/virtio-ccw.h

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/include/uapi/asm/virtio-ccw.h`
- Tiny UAPI header for virtio-over-CCW guests: exposes vring alignment (`KVM_VIRTIO_CCW_RING_ALIGN`) and diagnose 0x500 subcode 3 notify constant (`KVM_S390_VIRTIO_CCW_NOTIFY`).
- Integration role is ABI glue between guest/kernel/userspace tooling and the s390 virtio-ccw hypercall path; no local dependencies beyond consumers including the constants.
