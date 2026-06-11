# Research: sources/bpf-next/include/uapi/linux/vhost_types.h

Source group: `group-003884-29fdfb6698c1`
Grouped report: `Docs/researches/groups/group-003884-29fdfb6698c1_research.md`

## `sources/bpf-next/include/uapi/linux/vhost_types.h`
- Purpose: shared struct/constant definitions backing the vhost ioctl ABI.
- Important symbols: vring structs (`vhost_vring_state`, `_file`, `_addr`, `_worker`), IOTLB messaging (`vhost_iotlb_msg`, `vhost_msg`, `vhost_msg_v2`), memory table structs, SCSI target config, vDPA config/range structs, and backend feature bits like `VHOST_BACKEND_F_IOTLB_MSG_V2`, `..._ASID`, `..._SUSPEND`.
- Dependencies/integration: depends on `linux/compiler.h`, `linux/virtio_config.h`, `linux/virtio_ring.h`; consumed directly by `vhost.h` ioctl definitions and by userspace vhost implementations.
- Risks/study notes: several APIs use flexible arrays or versioned message formats, so userspace must negotiate backend feature bits before choosing V1/V2 IOTLB messages or ASID semantics; comments document alignment requirements for guest memory tables and vring addresses.
