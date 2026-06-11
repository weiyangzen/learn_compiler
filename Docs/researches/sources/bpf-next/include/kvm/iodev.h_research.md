# Research: sources/bpf-next/include/kvm/iodev.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/kvm/iodev.h`
- Purpose: tiny abstraction for KVM I/O devices used in guest MMIO/PIO emulation paths.
- Important symbols/configuration: `struct kvm_io_device_ops` defines `read`, `write`, `destructor`; `struct kvm_io_device` only stores an ops pointer; `kvm_iodevice_init()`, `kvm_iodevice_read()`, `kvm_iodevice_write()` are thin wrappers returning `-EOPNOTSUPP` when the corresponding method is absent.
- Dependencies/integration: uses `gpa_t`, `struct kvm_vcpu`, and is consumed by in-kernel emulated devices such as VGIC I/O regions.
- Risks: wrapper helpers assume `dev->ops` is valid; chaining semantics (“non-zero means pass to next device”) live in the comment, not in type signatures.
- Study notes: the abstraction is intentionally minimal, so most device-specific behavior is in embedding structs.
