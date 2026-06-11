# Research: sources/bpf-next/include/uapi/linux/android/binderfs.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/android/binderfs.h`
- Purpose: Binder filesystem control ABI for creating binder devices dynamically.
- Important symbols/configuration: `struct binderfs_device` with device name and allocated major/minor; ioctl `BINDER_CTL_ADD`.
- Dependencies/integration: includes Binder core UAPI and exposes binderfs control-node functionality.
- Risks: name buffer is fixed-size `BINDERFS_MAX_NAME + 1`; userspace must interact through the binderfs control device, not regular Binder nodes.
- Study notes: very small header; main value is enabling dynamic device provisioning in namespaces/containers.
